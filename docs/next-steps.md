# Next steps

Ideas parked while building. Each one ends up in one of two places:

- **Built:** implemented later, with a pointer to the phase doc that covers it, so it's clear how the design evolved.
- **Future work:** left unbuilt and summarized in the README under "What I'd do next".

Status values: `parked`, `building`, `built`, `future work`.

| Idea | Why it matters | Depends on | Status | Outcome |
| --- | --- | --- | --- | --- |
| Ready-time estimate for the overflow pool | If the overflow pool will be ready in, say, 30s and the base pool's headroom budget covers 30s at the current rate, keep new requests on the base pool for that window instead of sending them to a pool that will fail them | A trustworthy ready-time signal from the autoscaler (hosted APIs don't provide one). The reactive fallback in Phase 3 | parked | |
| Prefix-warm trickle | Send the app's real system prompts as trickle traffic, so the overflow pool already has them in its prefix cache when spill starts. One chart, cold versus prefix-warm TTFT | Phase 3 trickle traffic | parked | |
| llm-d Router as a baseline | Compare against a real open-source LLM router, not just the setups built here | Envoy and the router's standalone mode | parked | |
| Kubernetes on a local kind cluster | Run the pools as deployments and scale the overflow pool on the gateway's spill signal | Only if the deployment target is Kubernetes | parked | |
| Data-classification-aware spill | Tag each request by where it may run (for example any cloud, in-country only, a specific compliant region, or on-prem only). Only eligible traffic spills, and cloud-eligible traffic spills first, reserving on-prem headroom for restricted traffic. Also a cost lever. | A trusted upstream that classifies requests (never the client). More than one overflow pool with eligibility rules | parked | |
| Live chat demo | A small gated chat site with a tiny capacity (say 2 conversations on the primary). Replies are colored by pool (blue for primary, purple for backup), so an interviewer can open a third tab and watch it spill, then watch what happens when a primary chat ends. Shows the policy working in real time instead of in a chart. | Phase 3 spill and sticky conversations, a decision on what answers the chats (simulator text, a small local model, or a hosted API), auth and a spend cap if it's ever public | parked | |
| Move long chats back to the primary | A conversation that spilled stays on the expensive backup for as long as it lasts. Moving it back to the cheap primary between turns, once there's room, costs one slow turn and saves the rest. A cost-versus-latency policy. | Phase 3 sticky conversations, a stateless chat API, the same model on both pools | parked | |
| Soak-test the small-model pool | The Phase 3 ladder results lean on a small-model pool whose settings are a guess. Its X should be measured the same way as the base pool's, and degrade should use it | Phase 2 soak scripts | built | Llama 3.2 3B Instruct measured on the real L40S in the second GPU run, see phase-5.md "A real small model". The guess was too fast by about a third, and the final reruns use the measured settings |
| Conversations in the load generator | Sticky conversations are built and unit tested but the load generator sends single requests, so the prefix-cache benefit is never measured | A conversation model for the traffic mix | built | `-sessions` in the load generator, see phase-5.md "Sessions". It turned up a bug where conversations got stuck on the small-model pool. The simulator has no prefix cache, so the simulated runs don't show its benefit. The second GPU run measured it on real vLLM, see phase-5.md "Prefix caching". |
| Per-class lanes | One X and one spill rule can't fit both chat conversations and one-shot API calls. Conversations grow long prompts and users read between turns, API calls are short and independent. Each class needs its own target, its own share of the base pool and its own way of counting load | A trusted way to tell classes apart (API key, route, or the conversation header). Phase 5's prompt weighting | parked | |
| Async and batch deferral | The ladder's middle step defers work that can wait. Needs a request type that marks it and a queue to hold it | Batch traffic in the mix | parked | |
| Cost of mistuned windows and spill line | Show what a wrong fast window, slow window or spill line costs, in missed targets or overflow spend, so the 30s and 0.85 defaults read as chosen, not guessed | A moderate-spike curve. Phase 3 runs as the defaults to compare against | parked | |
| Per-client shed limits | In Phase 4, clients that ignore Retry-After made a slow-overflow keynote 5 points worse for everyone. A per-client budget for retries after a 429 stops a few impatient clients from crowding out the rest | Client identity from a trusted upstream | parked | |
| Hung overflow replicas | Phase 4 simulated a dead replica as connection refused. One that accepts connections and then hangs only showed up as 2-minute timeouts | A simulator hang mode | built | First-token deadline outside the base pool, see phase-4.md "Slow and hung replicas". |
| Stall detection by progress | A stuck engine that still serves metrics with a growing queue looks busy, so the deadline leaves it alone. A replica with requests running and no new tokens generated is stuck, not busy. The same signal could help tell a broken slow pool from a busy one | vLLM's generated-token counter, polled by the guard | parked | |
| Rate window at startup | The rate divides by the full window even before the window has filled, so it reads low right after the gateway starts: 30s for the fast rate, two minutes for the slow one. A gateway that restarts in the middle of a spike would be up to 30s late to spill. Dividing by the time since the first request, capped at the window, would fix it | Nothing | parked | No effect on the documented runs: each starts a fresh gateway and the curves stay under the spill line for the first 330s or more. Spill-off already guards against it by also checking the fast rate |

## Notes

Add detail for an idea below its row when there is more to say than fits in the table.

### Ready-time estimate for the overflow pool

Raised while designing the overflow-not-warm alert. Phase 3 builds the reactive version (retry once on the base pool before the first token, bounded by the headroom budget). This is the planned version. Move the spill line lower only if experiments show the headroom budget running out too often, since that costs on-prem utilization every day.

### Data-classification-aware spill

Raised while scoping multi-region and compliance. Not every request may leave owned hardware: "what are your opening hours" can run anywhere, while sensitive data may be limited to one country, one compliant cloud region, or on-prem only.

This changes the capacity math, not just routing:

- Restricted traffic can only use on-prem (or a compliant pool), so the on-prem pool must carry the restricted share at peak on its own. X has to be checked against that share, not just total load.
- The spill line becomes per class. Cloud-eligible traffic should spill first, and possibly earlier than the global line, so on-prem headroom is kept for traffic that has nowhere else to go.
- The degradation ladder differs per class: restricted traffic cannot fall back to the cloud, so it degrades or sheds sooner when on-prem is full.
- Cost: spilling only cheap-to-move traffic can reduce how much compliant capacity is needed.

### Live chat demo

Raised after Phase 1. Not excessive if it stays small: the gateway already tags every response with the pool that served it, so the coloring is mostly front-end work. Things to decide when it's picked up:

- **What "the next step" is when a primary chat ends.** With sticky conversations, the purple chat stays on the backup until it ends, and the next new conversation takes the free primary slot. That's the designed behavior, and it's worth showing on purpose.
- **What answers the chats.** The simulator returns filler text, which is fine for showing routing but looks odd in a chat. A small local model or a hosted API gives real answers but adds cost or setup.
- **Where it runs.** Running locally and screen-sharing avoids hosting, auth and abuse problems. A public site needs a login, rate limits and a hard spend cap.
- **Capacity in conversations, not tokens.** "2 slots" is a simplified X for the demo, and the demo should say so.
- **Demo settings, same code.** A trigger smoothed over minutes won't notice 3 or 4 hand-typed prompts. The demo needs its own config: each replica takes 1 request at a time (2 replicas in the primary pool), X counted in conversations in flight, and rate windows of seconds instead of minutes so it reacts as you type. The charts carry the at-scale numbers.

### Move long chats back to the primary

Raised while discussing the live chat demo. Why a spilled conversation stays on the backup by default, and when it could move back:

- **Context isn't what's lost.** OpenAI-style chat APIs are stateless: the client sends the whole conversation every turn. Any replica running the same model can answer the next turn correctly.
- **What's lost is the prefix cache.** The backup replica has already processed the conversation so far. A primary replica would have to re-read the whole history before answering, so that turn's time to first token goes up, and more so the longer the chat is. Staying put is about speed, not correctness.
- **When moving really does break things.** If the backend keeps conversation state on the server instead of taking the full history each turn, the other pool doesn't have the context at all. If the backup runs a different model, the answers change voice or quality partway through a chat.
- **The case for moving back.** Every turn on the backup costs more than it would on the primary. For a long chat, one slow turn may be cheaper than many expensive ones.

A policy could weigh it per conversation:

- Move back only between turns, never during a streaming response.
- Move back only when the primary has room below the spill line, so the move doesn't push it back over.
- Favor moving conversations that are likely to keep going (many turns so far, recent activity) and leave short ones where they are.
- Measure it: the TTFT hit on the moved turn against the cost saved for the rest of the conversation.

### Per-class lanes

Raised in Phase 5, when sessions made prompts much longer and the spill line started firing in normal traffic. Weighting prompt tokens less fixed it for chat, but that weight is tuned for one kind of traffic. It's the same problem as caching rules for a web app: you don't cache a checkout call the way you cache a product page, because they behave differently, and one rule for both gets one of them wrong.

Traffic that behaves this differently:

- **Chat conversations:** prompts grow every turn, users read between turns, and people notice a slow first token.
- **One-shot API calls:** short independent requests, often from code, where total time matters more than the first token.
- **Batch work:** can wait minutes, so it should be deferred, not spilled.

What lanes would need:

- **A trusted classifier.** API key, route, or the conversation header, set upstream and never trusted from the client.
- **Per-class targets and per-class X.** Each class gets its own latency target and its own way of counting load. Prompt weight for chat, maybe plain tokens or requests for API calls.
- **A budget per class inside the base pool.** The classes still share the same GPUs, so they can't each have fully separate rules. Each gets a share of X, and spill starts per class when that class goes over its share.
- **Per-class ladders.** Batch defers first, then low-priority chat degrades. API calls might shed with a Retry-After instead of being degraded, since a caller can't tell it got a smaller model.

The project only covers chat, tuned on its own, on purpose. This is how it would grow to a mixed workload.

### Cost of mistuned windows and spill line

Raised after Phase 3. A quick replay of the sharp-spike traffic (no simulators, just the trigger math on the demand each request adds) already shows the tension:

| Fast window | Delay after the keynote starts | Seconds over the spill line while traffic was quiet |
| --- | --- | --- |
| 5s | none | 38 |
| 10s | none | 13 |
| 30s | none | 0 |
| 60s | 3s | 0 |
| 120s | 13s, about 100,000 tokens of excess landing on base first | 0 |

A short window pays for overflow on noise. A long one reacts late. The keynote is a 6x jump, so it hides how late a long window can be. A moderate spike just over X would show it better, and that's the kind of spike people tune for and then miss.

Plan when this is picked up: add a moderate-spike curve, sweep one setting at a time from the defaults (fast window 5s, 30s, 120s, slow window 30s, 2 min, 10 min, spill line 0.75, 0.85, 0.95), and chart each setting as on-target share against overflow cost.
