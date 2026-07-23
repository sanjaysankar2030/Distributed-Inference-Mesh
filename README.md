# Distributed-Inference-Mesh
# Distributed AI Inference Mesh — Project Reference

A peer-to-peer inference load balancer for a LAN cluster of machines, built by extending schollz/peerdiscovery (UDP multicast peer discovery, MIT licensed).

This document exists so that if you come back to this project in six months, you can read this file top to bottom and remember exactly what you were building, why, and how.

## Table of contents

- One-sentence pitch
- Why this project exists
- Core concepts, explained from scratch
- System architecture
- Request lifecycle, step by step
- Load metrics — what and how
- Failure handling
- Wire formats
- Project structure
- Tech stack and why
- Build roadmap
- Final-year-project considerations
- What this project is NOT
- Where this could be used in the real world
- Resume / interview talking points
- Glossary
- Future extensions
- Quick reference cheat sheet

## One-sentence pitch

A fault-tolerant, peer-to-peer AI inference router written in Go: nodes on a LAN discover each other via UDP multicast, gossip live load metrics to each other, and route plain HTTP inference requests to whichever peer currently has the most spare capacity — with automatic failover when a node dies.

## Why this project exists

The problem: one computer running an AI model can only handle so many requests at once. Every inference request (a prompt going in, an answer coming out) ties up CPU/GPU for however long generation takes. If many requests arrive at once, they queue up and users wait longer and longer.

The naive fixes and why they're bad:

- Buy one very expensive machine that can handle peak load — wasteful, since load isn't constant, and you're paying for capacity that sits idle most of the time.
- Manually tell each client which server to use — doesn't scale, and breaks the moment a server goes down or gets overloaded, because nothing adapts automatically.

The actual fix: spread requests across several ordinary machines that each already have a copy of the model loaded, and have the system automatically figure out, in real time, which machine is least busy right now — and automatically stop sending requests to any machine that's gone offline.

That's the whole project. Discovery (finding peers), gossip (knowing their load), and routing (picking the best one) are the three pieces that make this work.

## Core concepts, explained from scratch

### UDP multicast

Regular network communication is usually unicast — one sender talks to one specific receiver by IP address. Multicast is a third mode: a sender writes a packet to a special multicast group address (IPv4 range 224.0.0.0–239.255.255.255; this project uses 239.255.255.250 by default), and every host on the local network that has "joined" that group receives a copy — without the sender needing to know who's listening or how many peers exist.

Mechanically:

- Hosts join a multicast group via IGMP (IPv4) — this tells local switches "deliver packets for this group to me."
- Delivery is one-to-many, and it's restricted to the local network segment (one broadcast domain / one subnet) unless routers are explicitly configured to forward multicast traffic — most home/office/cloud networks don't do this by default.
- Like all UDP, it's connectionless and has no delivery guarantees — a packet can be lost and nobody automatically retries it. That's fine here because nodes re-announce themselves repeatedly on a timer, so a single lost packet doesn't matter.

Why it fits this project: every node can periodically shout "I'm here, this is my current load" into the multicast group, and every other node just listens. No central directory server is needed to know who else exists.

### Inference

- Training = the model learning. Slow, expensive, happens once (or occasionally). You are not doing this in this project — you use an already-trained model.
- Inference = using a trained model. Every time a prompt goes in and an answer comes out, that's one inference request. This happens constantly, every time someone uses the system, and costs real compute every single time.

This project distributes inference, not training. The model itself never moves between machines — each node has its own independently loaded copy of the model already running. Only the request and the answer travel across the network.

### Model instances — separate, not shared

Each node runs its own independent instance of the model: a separate process, its own memory/GPU allocation, loaded independently. There is no single shared model that multiple computers reach into together.

Analogy: three people each owning their own copy of the same textbook, not three people passing around one shared book.

(There's a genuinely different and harder technique called model parallelism, where a single model's layers are split across multiple GPUs/machines — used when a model is too big to fit on one GPU. This project does not do that. Good to know the term exists in case it comes up in an interview or viva, but it's out of scope here.)

### Load balancing / routing

Once you know several nodes exist and how busy each one is, routing is the decision of which node should handle the next incoming request. Strategies range from simple (round-robin: just take turns) to smarter (least-loaded: pick whoever currently has the lowest load) to learned (predict expected latency per node using a small trained model, pick the lowest predicted value — see the final-year-project section).

### Failover

If a node stops responding (crashed, network dropped, powered off), the rest of the system needs to notice and stop routing requests to it — automatically, without a human intervening. This project detects failure two ways:

- Passive: a node stops broadcasting its multicast heartbeat; after a timeout with no heartbeat, it's removed from the peer table.
- Active: a forwarded HTTP request to that node times out or gets connection-refused — mark it stale immediately (don't wait for the multicast timeout) and retry against the next-best peer.

## System architecture

```
                    ┌────────────┐

                    │   Client   │

                    └─────┬──────┘

                          │ HTTP POST /infer

                          ▼

                ┌───────────────────┐

                │   Entry node       │   (any node — no fixed load balancer)

                │   (router)         │   Picks least-loaded peer

                └─────────┬─────────┘

          ┌────────────────┼────────────────┐

          ▼                ▼                ▼

   ┌────────────┐   ┌────────────┐   ┌────────────┐

   │   Node A   │   │   Node B   │   │   Node C   │

   │ Load: 80%  │   │ Load: 20%  │   │  Offline   │

   │   busy     │   │  ← picked  │   │            │

   └────────────┘   └────────────┘   └────────────┘

          └────────────────┴────────────────┘

             UDP multicast: heartbeat + load info

                exchanged between all nodes
```

Key idea: there is no fixed load balancer. Every node runs the same code — discovery agent + HTTP server + router. Any node can act as the entry point a client happens to hit. That node decides, using its own local view of the peer table (built from multicast gossip), whether to serve the request itself or forward it to whoever's least busy.

This is a decentralized design, not a client → dedicated-load-balancer → servers design. That's a deliberate and interview-worthy choice: it means there's no single point of failure at the routing layer itself (if you build a version with a dedicated, always-the-same load balancer, that load balancer becomes a new single point of failure — this design avoids that).

## Request lifecycle, step by step

1. Client sends a request — a plain HTTP POST /infer with a JSON body, to any node in the cluster (say it lands on Node A).
2. Node A checks its peer table — a map[string]NodeInfo built entirely from UDP multicast gossip it's received over time. It sees Node B is at 20% load, Node C hasn't sent a heartbeat recently and is marked offline.
3. Node A decides: it compares its own load against its peers' and picks whoever's best right now — say Node B.
4. Node A forwards the request — a normal http.Post() call to Node B's /infer endpoint. This is exactly like any client calling any server; nothing exotic is happening at the network level.
5. Node B actually runs inference — it has the model loaded locally (e.g. via Ollama's local REST API), processes the prompt, generates the answer.
6. Node B returns the answer to Node A, which relays it back to the original client. The client never needs to know that routing happened — from its point of view it just got an answer.

In parallel, at all times: every node is broadcasting its own load info via multicast every few seconds, and listening for broadcasts from everyone else, keeping every node's peer table roughly up to date.

## Load metrics — what and how

There is no single universal "load" number — real systems combine a few signals. What to use here, roughly in order of ease of implementation:

| Metric | What it tells you | How to get it (Go) |
|--------|-------------------|-------------------|
| Queue length | How many requests are currently in-flight on this node | An in-process counter: increment on request start, decrement on completion. No OS access needed — start here. |
| Recent average latency | How long recent requests actually took | Rolling average of the last N request durations, kept in memory |
| CPU usage % | General system busyness | gopsutil library, cpu.Percent() — one line |
| GPU utilization / free VRAM | Directly relevant if serving on GPU | Shell out to nvidia-smi --query-gpu=utilization.gpu,memory.free --format=csv and parse it (Go has no native GPU query API) |
| Requests per second | Sustained load over time | Sliding window counter |

Recommended starting point: queue length only. It's the simplest, needs zero external dependencies, and is the metric that most directly answers "will this node make me wait." Add CPU% next if a richer signal is needed. Only bother with GPU metrics if actually running on GPU hardware.

Nodes broadcast raw data, not a pre-computed score — e.g. {queue_len: 2, cpu_pct: 45} — and the router on the receiving end decides how to weigh things. This means the scoring formula can be tuned or swapped (including swapping in a trained model later) without changing what any node announces.

Example simple combined score:

```go
type NodeInfo struct {
    ID          string
    QueueLen    int
    CPUPercent  float64
    LastLatency time.Duration
}

func loadScore(n NodeInfo) float64 {
    // lower is better — router sorts candidates by this
    return float64(n.QueueLen)*10 + n.CPUPercent*0.5
}
```

This [QueueLen, CPUPercent, LastLatency] tuple is also exactly the feature vector you'd feed into a small trained model for the ML-router extension (see the final-year-project section) — instead of hand-picked weights like *10 and *0.5, a trained model predicts expected latency and the router picks whoever has the lowest predicted value.

## Failure handling

Two independent detection paths, so failure is caught fast either way:

- Passive (heartbeat timeout): each node's multicast broadcast acts as a heartbeat. If a peer's entry in the local peer table hasn't been refreshed within a TTL window (e.g. 10 seconds), it's pruned and treated as offline.
- Active (request failure): if a forwarded request to a peer times out or gets connection-refused, mark that peer stale immediately — don't wait for the next multicast timeout — and retry against the next-best peer.

The demo-worthy moment: kill a node mid-request, and the system reroutes automatically without the client ever seeing an error. This is the single strongest "wow" moment for both a resume conversation and a viva demo.

## Wire formats

Both plain JSON over the network — no protobuf/gRPC (see tech stack for why that was deliberately dropped).

Discovery payload (broadcast via UDP multicast, replacing peerdiscovery's default random-string payload):

```json
{
  "id": "node-b",
  "model": "llama3.2:1b",
  "queue_len": 1,
  "cpu_pct": 22.5,
  "http_port": 8081
}
```

Inference request (POST /infer):

```json
{ "prompt": "summarize this in one line" }
```

Inference response:

```json
{
  "answer": "...",
  "served_by": "node-b",
  "hops": 1
}
```

The served_by / hops fields are small but worth keeping — during a demo they let you visibly show "this request landed on Node A, got forwarded to Node B" which makes the routing and failover behavior obvious to someone watching, instead of invisible.

## Project structure

```
distributed-inference-mesh/
├── cmd/
│   └── node/
│       └── main.go            # entrypoint: starts discovery agent + HTTP server
├── internal/
│   ├── discovery/
│   │   ├── discovery.go       # wraps/extends peerdiscovery; broadcasts NodeInfo payload
│   │   ├── peertable.go       # live peer registry: last-seen timestamps, TTL expiry
│   │   └── peertable_test.go
│   ├── router/
│   │   ├── router.go          # picks target peer (least-loaded / round-robin)
│   │   └── strategy.go        # pluggable selection strategies (incl. learned router later)
│   ├── inference/
│   │   ├── server.go          # HTTP handlers: /infer, /health, /status
│   │   ├── ollama_client.go   # proxies to a local Ollama instance (or any model backend)
│   │   └── local_model.go     # optional: tiny in-process fallback model
│   └── metrics/
│       └── metrics.go         # tracks queue length, CPU/GPU load, request counts
├── pkg/
│   └── types/
│       └── nodeinfo.go        # shared struct: NodeInfo{ID, Model, QueueLen, CPUPercent, Port, LastSeen}
├── docker-compose.yml         # spin up N nodes locally for demoing without extra hardware
├── go.mod
└── README.md
```

## Tech stack and why

| Choice | Why |
|--------|-----|
| Go | Matches the peerdiscovery library being extended; good fit for network/infra work; concurrency (goroutines) maps naturally onto "run discovery and HTTP server side by side." |
| Plain HTTP + JSON (not gRPC) | gRPC's genuinely useful feature here is server-streaming (for token-by-token output), but for a first version it adds tooling overhead (protoc, codegen) and hides the wire-level detail this project is meant to teach. HTTP+JSON is debuggable with plain curl, understood instantly by anyone reviewing the project, and doesn't block adding gRPC later as a deliberate, justified v2 upgrade for streaming. |
| UDP multicast (peerdiscovery, extended) | Already covered above — it's the whole point of the discovery layer. |
| Ollama (or any small local model server) | Lets you serve a real model without having to build or host inference infrastructure yourself — you're building the distribution layer, not a model server from scratch. |
| Docker Compose (optional) | Lets you demo "multiple nodes" on one laptop without needing several physical machines. |

A note on the gRPC decision specifically, since it came up directly during planning: gRPC was seriously considered and deliberately dropped for v1. The reasoning: this project's entire value is in the systems layer being understandable and inspectable, and gRPC's binary framing plus generated stubs work against that for a first build. If streaming output becomes a real feature you want, add gRPC later with a clear justification ("started with REST, migrated the inference path to gRPC streaming to support token-by-token output") — that's a stronger story than defaulting to gRPC because it's a trendy keyword.

## Build roadmap

**Phase 1 — Fork and understand (few days)** Clone peerdiscovery, read peerdiscovery.go / listener.go, run the existing ipv4 example across two machines or containers so multicast is seen working before anything is modified.

**Phase 2 — Extend discovery for load metadata (about a week)** Replace the random-string payload with the structured NodeInfo JSON above. Build the live peer table: map[string]NodeInfo, background goroutine pruning entries past their TTL.

**Phase 3 — HTTP inference service (about a week)** Each node runs an HTTP server wrapping a locally served model (proxy to Ollama's REST API, or any equivalent). /infer, /health, /status endpoints.

**Phase 4 — Routing / load balancing (about a week)** Client hits any node; that node checks the peer table and forwards to whoever scores best. Implement at least two strategies (round-robin and least-loaded) to be able to compare them.

**Phase 5 — Failure handling (few days — high value, do not skip)** Kill a node mid-run; confirm peers detect it (via missed heartbeats) and via active detection on a failed forward; confirm requests reroute automatically.

**Stretch / final-year additions** (see next section)
- Learned router (small trained model predicting latency, replacing hand-picked weights).
- Prometheus-style /metrics endpoint per node.
- Rendezvous-server fallback for cross-subnet/WAN peers (BitTorrent-style hybrid discovery).

## Final-year-project considerations

### The AIDS-relevance gap

As scoped above, this is a distributed systems / networking project that happens to serve AI models — the model itself is used off-the-shelf, not built or trained. Many AIDS project panels want to see an actual ML/data contribution, not just infrastructure around a model someone else made. Address this deliberately rather than hoping nobody asks.

### The fix: a learned router

Replace the hand-picked scoring formula (QueueLen*10 + CPUPercent*0.5) with a small trained model:

1. Collect data while running the system: features = [queue_len, cpu_pct, recent_latency, request_size], label = actually observed response latency for that request.
2. Train a small model — plain linear regression or a small scikit-learn regressor is enough; this does not need to be a deep learning model, and claiming it is one when it isn't will fall apart under panel questioning.
3. Route using the prediction instead of the raw heuristic: pick whichever node has the lowest predicted latency.
4. Compare against the baseline (heuristic router) — this comparison is your results chapter, essentially for free, since you already built both.

### Report structure that falls out naturally

| Report section | Maps to |
|---|---|
| Abstract / problem statement | Why this project exists |
| Literature survey | Existing peer discovery, load balancing, and distributed inference systems (see note below) |
| System design | System architecture diagram + wire formats |
| Implementation | Project structure + phases 1–5 |
| Evaluation / results | Heuristic vs learned router comparison: latency, throughput, failover time, success rate under induced failure — with graphs |
| Conclusion / future work | Future extensions below |

### Literature survey starting points

(search these up when writing that section — don't just cite this document):

- Peer discovery / service discovery: mDNS/DNS-SD, Bonjour, Consul, etcd
- Load balancing algorithms: round-robin, least-connections, weighted response time
- Distributed inference / model serving: Ray Serve, KServe, Triton Inference Server (as points of comparison — your project is a much smaller, LAN-scale, peer-to-peer take on the same underlying problem)
- Gossip protocols: SWIM, epidemic/gossip-based failure detection (relevant background for why heartbeat-based peer tables work at all)
- BitTorrent's hybrid discovery model (local + tracker) — a good citable precedent for the "extend beyond LAN" future-work section

### Suggested two-semester timeline

(typical TN BTech structure)

- **Semester 1 (Phase 1 review)**: literature survey, system design, working discovery + basic routing (roadmap Phases 1–4).
- **Semester 2 (Phase 2 review / final viva)**: failover, learned router, benchmarking, full report, demo polish.

### Viva-readiness checklist

Be ready to answer, honestly and specifically:

- "Why linear regression and not a neural network?" → not enough data to justify a complex model; simpler model avoids overfitting on a small dataset; interpretable.
- "What's your evaluation metric?" → have an actual number ready (e.g. "MAE of X ms on held-out requests").
- "What happens if two nodes are both least-loaded at once?" → tie-breaking rule (e.g. pick by lowest node ID, or random among ties).
- "Why UDP multicast and not something else?" → be able to explain the concept from scratch (see Core concepts above).
- "Why not gRPC?" → have the actual reasoning ready (see Tech stack).

## What this project is NOT

Being explicit about scope boundaries is a strength in a report/viva, not a weakness — panels respect a project that clearly states its limitations over one that overclaims.

- Not WAN/internet-scale — UDP multicast discovery only works within one local network segment by default. Extending beyond that requires a rendezvous/bootstrap server (see future extensions) — a real, well-understood pattern, but not built in the base version.
- Not model parallelism — this project does not split a single model across multiple GPUs/machines. Each node runs its own complete, independent copy of the model. Model-parallelism is a genuinely different and harder problem.
- Not training infrastructure — this project distributes inference only. No model training happens here (unless you count the small learned router, which is a separate, tiny model predicting latency — not the inference-serving model itself).
- Not a production-grade system — no authentication/encryption on the multicast traffic or the HTTP calls by default (anyone on the LAN could inject fake peer info or hit the /infer endpoint directly). Worth mentioning as a known limitation / future work item rather than pretending it's production-secure.

## Where this could be used in the real world

Given the LAN-only constraint above, these are the genuinely appropriate use cases (not places you'd need WAN support to make sense of):

- Home/office LAN AI cluster — several ordinary machines pooling combined inference capacity instead of one machine doing everything.
- On-prem / air-gapped inference — organizations that can't send data to the cloud (compliance, sensitive data, government/defense contexts) need exactly this: local-only discovery and routing.
- Classroom/lab clusters — a college lab with 10–20 machines on one subnet is this project's natural habitat, and doubles as an easy real demo environment.
- Edge/IoT device swarms — a factory floor or smart building with multiple edge devices discovering and load-sharing locally without depending on internet connectivity.
- Robotics/drone fleets on a local mesh network — multiple robots on shared Wi-Fi discovering which one has spare compute for a task.

To go beyond LAN, the well-known pattern (used by BitTorrent, among others) is a hybrid model: keep local multicast discovery for same-network peers, and add a small always-on rendezvous/bootstrap server that peers register with over regular HTTP so they can also find and route to peers on other networks. This is a legitimate stretch goal, not a requirement for the base project to be useful.

## Resume / interview talking points

### One-liner:

"Designed and implemented a fault-tolerant, peer-to-peer AI inference router in Go: extended a UDP-multicast discovery library to gossip live load metrics between nodes, built an HTTP-based request router with automatic failover, and added a learned router that predicts per-node latency to improve on a hand-tuned heuristic baseline."

### Things to be ready to explain, unprompted, in an interview:

- What UDP multicast is and why it fits discovery (don't just name-drop it).
- The full request lifecycle, step by step (see above) — this is the question most likely to actually get asked.
- Why HTTP+JSON over gRPC for v1, and under what condition you'd add gRPC.
- How failure is detected two different ways, and why both matter (heartbeat timeout is slow but reliable; active detection is fast but only triggers on an actual failed call).
- The heuristic-vs-learned-router comparison, with real numbers.

## Glossary

- **Inference** — using an already-trained model to produce an output from an input (as opposed to training, which is how the model learned in the first place).
- **Multicast** — one-to-many network delivery to a group address; contrast with unicast (one-to-one) and broadcast (one-to-all-on-segment).
- **IGMP** — Internet Group Management Protocol; how hosts tell the local network "I want packets for this multicast group."
- **Heartbeat** — a periodic "I'm alive" signal; here, each node's repeated multicast broadcast doubles as its heartbeat.
- **Peer table** — the local, per-node in-memory record of which other peers are currently known to be alive, and their last-reported load.
- **TTL (in this context)** — how long a peer table entry is trusted before being pruned if no fresh heartbeat has arrived.
- **Failover** — automatically routing around a failed node without human intervention.
- **Load balancing** — deciding which of several available servers should handle the next request.
- **Model parallelism** — splitting a single model's layers across multiple GPUs/machines (not used in this project; mentioned for context/interview purposes only).
- **Gossip protocol** — a class of protocols where nodes periodically exchange state with each other, and information spreads through the network without a central coordinator.

## Future extensions

Roughly in order of how much value they add relative to effort:

- **Learned router** (see final-year section) — high value, moderate effort, directly addresses the AIDS-relevance gap.
- **Active failure detection tightening** — shorter timeouts, retry-with-backoff logic.
- **Prometheus /metrics endpoint** — shows awareness of observability practices; low effort once metrics are already being tracked internally.
- **Rendezvous-server WAN fallback** — genuinely valuable but adds real complexity (NAT traversal is its own rabbit hole); do this only after the LAN version is solid, and scope it clearly as a "v2 extension" rather than blocking the core deliverable on it.
- **gRPC streaming for token-by-token output** — a legitimate v2 upgrade if you want to demo live-typing-style output, with a clear justification for the switch.
- **Basic auth/signing on multicast payloads** — addresses the "not production-secure" limitation noted above; HMAC-sign payloads with a shared secret so forged peer announcements are rejected.

## Quick reference cheat sheet

- **What problem does this solve?** One machine can't handle all inference requests alone; spread requests across several machines and automatically route around failures.
- **How do nodes find each other?** UDP multicast — periodic broadcast + listen, no central registry.
- **How is load measured?** Start with queue length; add CPU% if needed; GPU metrics only if actually running on GPU.
- **How does routing work?** Entry node checks its local peer table, forwards via plain HTTP to whoever scores best.
- **How does failover work?** Heartbeat timeout (passive) + failed-request detection (active), whichever triggers first.
- **Why not gRPC?** Adds tooling overhead and hides wire-level detail for v1; add later specifically for streaming if needed.
- **Is this WAN-capable?** No, LAN-only as built. WAN requires a rendezvous-server extension (future work, not required).
- **What's the ML contribution for a final-year project?** A small trained model predicting per-node latency, replacing the hand-picked heuristic — compared against the baseline in the results chapter.