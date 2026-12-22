# Design note: utilization-based spillover for LLM serving

Status: Phase 5 done. X and the spill line were first measured in simulation ([phase-2.md](phase-2.md)), the policy was run against the baselines ([phase-3.md](phase-3.md)) and against a long event and a failing overflow pool ([phase-4.md](phase-4.md)). Phase 5 calibrated the simulator on a real L40S, re-measured X, and reran the comparisons on the measured settings ([phase-5.md](phase-5.md)).

## Problem

An LLM service runs on a fixed pool of owned GPUs. That capacity is already paid for, so every token served elsewhere costs extra. Traffic is mostly steady, with large, short, predictable-in-shape spikes (a product launch, a keynote, an embargo lifting).

Today's common answers are weak:

- **Size the owned pool for the peak.** Expensive GPUs sit idle most of the time.
- **Pre-scale a cloud pool on a schedule.** Someone has to remember, guess the timing, and extend it when the event runs long.
- **Reactive autoscaling.** A cold GPU replica has to load model weights before it serves anything, so capacity arrives after the spike has already hurt users.
- **Health-based failover** (for example, a load balancer's backup priority level). It moves traffic only after hosts are already failing health checks, which is too late and wrong for overload. With Envoy's defaults, a priority level counts as unavailable only once fewer than 72% of its hosts are healthy.

## Goal

Run the owned pool as close to its tested, sustainable capacity as is safe, and send only the excess to a cloud overflow pool that is kept warm by trickle traffic. No schedules and no human pre-scaling. When both pools are full, degrade the service gracefully and alert, instead of failing requests.

The trigger is **utilization**, not host health: traffic moves before anything is unhealthy.

## Origin

The pattern is a familiar one from traffic steering for regular web APIs and content delivery: a smoothed request-rate counter, a spill line set below load-tested capacity, a second longer-window counter so short dips don't end the spill, and trickle traffic that keeps the cloud pool warm and on current code. This project applies it to LLM serving and documents what had to change.

## Architecture

```
load generator ──▶ gateway (Go) ──▶ base pool (owned, fixed size)
                      │      └────▶ overflow pool (cloud, trickle-warm, scales on spill)
                      │      └────▶ small-model pool (degraded tier)
                      └── polls each replica's /metrics every ~250 ms
Prometheus + Grafana scrape the gateway and all replicas: dashboards and alerts only, never routing.
```

Overflow replicas that refuse connections, return server errors, or miss a time-to-first-token deadline 3 times in a row are taken out of rotation for 30 seconds. This is standard outlier detection, the same idea as Envoy's consecutive gateway failures. In production Envoy or the inference gateway in front of the pools would do it, not this code. The deadline is 3s plus 2s per 1,000 prompt tokens, so a long prompt isn't mistaken for a stalled replica. A request that misses the deadline can still fall back to base since nothing has been sent to the client. The exception is a replica that's late because it's busy. If its own metrics show a queue, the request is left to finish and the miss doesn't count against it, since ejecting a busy replica in the middle of a spike takes away capacity right when it's needed most. Ejection only deals with broken replicas. When to spill is still decided by utilization. See [phase-4.md](phase-4.md).

Inside each pool, the gateway uses least-outstanding-requests. The llm-d router handles prefix-cache and KV-aware routing, and are out of scope for this project.

## Capacity X

### Terms

- **TTFT:** time to first token, how long it takes for the first response token to land on the client's device.
- **ITL:** inter-token latency, time between each token being issued.
- **Sustainable capacity (X):** the load a pool can carry for as long as it needs to without suffering for it. It is not the maximum the hardware can be pushed to. How long "as long as it needs to" is depends on the workload. A live broadcast might call for 2 to 3 hours. This project only needs steady state, so each step is held for a few minutes. Found with a soak test: over the whole run, p95 for TTFT and p95 for ITL stay under target, the queue does not grow, there are no errors, and nothing drifts over time (latency, memory, KV cache use).
- **Spill line:** a fraction of X where spilling starts, leaving headroom below X.
- **Quiet:** a lightly loaded system with nothing queued. Phase 2 measured it at 0.5 requests/s, the lowest step of the soak test.
- **Under pressure:** a short-term warning on one replica, from vLLM's own metrics (requests waiting, KV cache nearly full), that it is heading past what it can sustain even though the pool's rate is still below the spill line. Used only as a fast guard.
- **Full:** a pool at its own X. Used for the overflow pool in the ladder.


This document avoids the word "saturated", which usually means pushed to the limit.

### Measuring X

The base pool was soak-tested at stepped loads, and the highest step that meets every condition above for the full run was used as the value. In simulations, this is cheap, however it only shows steady-state behavior. Slow drift (memory, fragmentation, logging, connection exhaustion) only shows on real hardware over longer runs, which is out of scope for this project.

Load is measured in **tokens per second** (prompt plus output), not requests. This is because token length impacts server capacity, not request count. The gateway counts each request once, when it comes in, before it knows how long the answer will be:

- **Prompt tokens** are estimated from the request body. The estimate is a word count, which matches the simulator's tokenizer. A real deployment would use a real tokenizer.
- **Output tokens** are the `max_tokens` coming in the request, since that's the most it can cost. A request that doesn't set one counts as 256.
- **A prompt token can count for less than an output token** (`-prompt-weight`). It's 1 in Phases 1 to 4 and 0.05 after Phase 5. See [phase-5.md](phase-5.md#tuning-spill-for-chat-traffic).

The tokens a response really generated come from the usage report at the end of the stream. They go into the metrics, not into the rate that drives spill. The one exception is `-learn-output`, which is off by default: it keeps a running ratio of generated to requested output tokens and counts the next requests' `max_tokens` at that ratio. See [phase-5.md](phase-5.md#counting-the-output-a-request-gets-not-what-it-asks-for).

Phase 2 measured X for the simulated 3-replica pool at about 3,500 tokens/s, with latency targets set per prompt size at twice what a quiet system delivers. See [phase-2.md](phase-2.md).

The spill line is a configured fraction of X (0.85 to start, which leaves 15% headroom. What a different line would cost is parked in [next-steps.md](next-steps.md)). The headroom below X absorbs a misbehaving replica and buys time for the overflow pool to scale.

## Signals

| Signal                         | Source                            | Window                                    | Used for                                                                        |
| ------------------------------ | --------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------- |
| Fast rate                      | Gateway's own token counter       | short (30s, see [phase-3.md](phase-3.md)) | Spill on                                                                        |
| Slow rate                      | Gateway's own token counter       | long (e.g. 2 min moving average)          | Spill off                                                                       |
| In-flight requests per replica | Gateway                           | instant                                   | Routing inside a pool. Spill-off waits for streams to finish                    |
| Waiting requests, KV cache use | vLLM `/metrics`, polled directly  | ~250ms | Fast guard: spill early if a replica is under pressure before the rate shows it |
| Observed TTFT and ITL          | Gateway, on the streamed response | rolling                                   | Alerts and results. Same measurement for every pool                             |

## The ladder

Each step has an on threshold and a lower off threshold (hysteresis), so the gateway does not flap.

| Level      | Enters when                                                        | What changes                                                                                                                                                                                                                                                                                                        |
| ---------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0. Normal  | Default                                                            | Base pool serves everything. A small trickle (e.g. 1 to 2%) goes to the overflow pool to keep it warm and verify it.                                                                                                                                                                                                |
| 1. Spill   | Fast rate crosses the spill line, or the fast guard trips          | New conversations above the line go to the overflow pool, which starts scaling. Conversations already in progress stay where they are.                                                                                                                                                                              |
| 2. Degrade | Overflow pool is also near its current capacity, or not yet scaled | Only the excess traffic that cannot be handled by either pool is degraded. Low-priority requests in the group go to the small-model pool, or if that is still insufficient, receive  a lower output-token cap if there is none. Base keeps room for high-priority demand first. High-priority traffic is untouched. |
| 3. Shed    | Degradation is not enough                                          | Lowest-priority requests get 429 with a jittered Retry-After. Last resort only.                                                                                                                                                                                                                                     |

Leaving a level uses the slow rate, and only once the fast rate is also back under the line. Requests already streaming finish where they are.

### Falling back to the base pool when overflow is not ready

If a request sent to the overflow pool fails before its first token (connection refused, not ready, timeout), the gateway retries it once on the base pool instead of moving down the ladder. This is safe because the client has yet to receive a response. A request that fails after tokens have streamed is never retried, as it would materially change the response. 

The base pool can absorb this because the spill line sits below X: the gap between them is a **headroom budget**. Fallbacks draw on it, and the gateway stops falling back when the base pool's load reaches X. From there the normal ladder applies (degrade, then shed). Fallbacks are counted and capped as a share of traffic, so a dead overflow pool cannot turn into a retry storm on the base pool.

The first version reacts only to failures. A later version can plan ahead with an estimate of when the overflow pool will be ready (see [next-steps.md](next-steps.md)).

Priority comes from a request header. In this demo the load generator sets it. In production it would have to be set by a trusted upstream (auth layer), never by the client.

## Alerting

Prometheus alert rules, shown in Grafana:

- **Degraded:** level 2 or higher for more than 1 minute. Users are getting a reduced service.
- **Shedding:** any 429s from level 3.
- **Long spill:** level 1 or higher for longer than a set time. Informational: the event is running long, nothing to do unless cost matters.
- **Guard blind:** the guard has had no fresh reading from a ready replica for more than a minute. The guard fails open, so a replica it can't read doesn't count and routing for it is on the token rate alone. That's the safe direction, but it shouldn't be silent. A poll only counts as a reading if it comes back with a 200 and at least one of the two metrics, and the gateway counts the polls that don't by reason.
- **Overflow not warm:** overflow replicas failing to start requests at any time, or trickle requests much slower than base while spill is off. The backup is not ready, so the next spike will hurt.
- **Falling back:** requests meant for the overflow pool are being served by the base pool. Shows how much headroom budget is left.
- **X looks wrong:** base pool misses its latency targets while below the spill line. Re-run the capacity test.

## Experiments

Same launch-day traffic curve (ramp, keynote announcement, embargo lift, long tail) against four setups:

1. **On-prem only.** Shows the problem.
2. **Health-based failover.** A standard load balancer with a backup priority level. Expected to spill late or not at all under overload.
3. **Reactive autoscaling of a cold cloud pool.** Expected to add capacity after the spike has hurt users.
4. **This design.** Utilization-based spill, trickle-warm overflow, degradation ladder.

Phase 4 then puts this design through two harder cases: an event that runs long with nobody stepping in, and an overflow pool that is slow or down.

## Hypotheses (what would prove this wrong)

Phase 3 results for each are in [phase-3.md](phase-3.md#hypotheses).

- H1: Setup 4 keeps p95 TTFT under target for a higher share of requests than setups 1 to 3 across the spike. Wrong if setup 3 matches it once cold start is realistic.
- H2: Setup 4 sends fewer tokens to the paid pool than scheduled pre-scaling would pay for, at the same latency target. Wrong if the trickle plus early spill costs more than a well-timed schedule.
- H3: Time from spill trigger to the overflow pool serving at target is shorter when trickle-warm than cold. Wrong if the difference is negligible.
- H4: Degradation keeps high-priority traffic on target when both pools are full, with fewer 429s than shedding alone. Wrong if the small-model tier fills too quickly to matter.

## Results reporting

Provisioning is compared in overflow replica-hours, not dollars, since every team prices GPUs differently. Simulated and real-hardware numbers are labeled separately everywhere they appear.

## How LLM traffic differs from regular web traffic

These are the places where a pattern built for ordinary request/response traffic has to change. The design handles the first five. The rest are noted for production.

| Difference | Why it matters for spillover | Handled here |
| --- | --- | --- |
| Request cost varies by 100x or more, and output length is unknown until the response ends | A request-rate trigger misfires | Capacity and triggers in tokens per second |
| Responses stream for seconds to minutes | Ending a spill does not free capacity at once | Spill-off waits for in-flight streams |
| Capacity is GPU memory (the KV cache), not CPU or connections | Replicas run out of memory headroom before CPU looks busy | Fast guard on vLLM waiting requests and KV cache use |
| A cold replica must load model weights, typically minutes | Reactive scaling arrives late | Trickle-warm overflow. Cold versus warm measured |
| Prefix cache: a replica that has seen a prompt's opening skips re-reading it | Moving a conversation to another pool loses that cache and slows it | Conversations stay on the pool they started on |
| Semantic caching returns a stored answer for a similar question | Can cut load in a spike, but risks wrong answers | Not built. Noted as a policy decision, not an infrastructure one |
| KV cache offload to CPU, disk or a shared store (for example LMCache) | Extends effective cache size, like a CDN shield tier | Not built. Lives inside the inference engine |
| Prefix and KV-aware routing within a pool (for example llm-d Router) | Raises cache hits | Not built. Mature open-source options exist |
| Different models give different answers | Spilling to a different hosted model changes output quality | Overflow runs the same model. The small-model tier is an explicit, priority-gated degradation |

## Next steps

Parked ideas live in [next-steps.md](next-steps.md).

## Scope and non-goals

This is a demonstration of one control policy, run against simulators and one real GPU, not a production system. Deliberately left out: in-pool cache-aware routing, KV offload, semantic caching, multi-region, autoscaler implementation details, authentication, Kubernetes, and deferring async or batch work (the traffic here is all chat, see [next-steps.md](next-steps.md)). Each would matter in production. None changes the question this project tests, which is whether utilization-based spill beats health-based failover, reactive autoscaling and on-prem-only on the same spike.

How each one is factored in depends heavily on the problem and the product. Multi-region for a healthcare or government service bound by strict data and privacy law looks nothing like multi-region for a customer-service bot answering menu questions for a multinational fast-food chain. The same goes for the others: a semantic cache that returns a stored answer to a similar question is fine for opening hours and unacceptable for anything specific to one patient. It applies to this design too: where the overflow pool may run, and whether a request may leave owned hardware at all, can be a legal constraint, and cloud cost considerations would be wholly irrelevant.
