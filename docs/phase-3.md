# Phase 3: spillover against the baselines

> Rerun on the final real-GPU settings in [phase-5.md](phase-5.md#the-final-reruns). The numbers below are from the original placeholder settings.

On the same launch-day spike, the full design kept **99.1% of requests on target**, against 25% for on-prem only, 25% for health-based failover and 76% for reactive autoscaling of a cold cloud pool. High-priority traffic was 99.4% on target. The cost was that a quarter of requests were degraded (sent to a smaller model or given a lower output cap) and 5 low-priority requests out of 3,277 got a 429. The paid overflow pool ran for 0.57 replica-hours, against 0.75 for an overflow pool left on for the whole event.

![Baselines vs this design](../results/phase-3-baselines.png)

All numbers are simulated. They show how the policies behave relative to each other on one curve, not what real hardware would do. Phase 5 checks the base numbers on a real GPU.

## Results

Every run replays the same 15-minute curve with the same seed (see [phase-1.md](phase-1.md)), so only the policy changes.

| Setup | On target | High priority on target | Failed | 429 | Degraded | Tokens served by overflow | Overflow replica-hours |
| --- | --- | --- | --- | --- | --- | --- | --- |
| On-prem only | 25.0% | 23.2% | 6.4% | 0 | 0 | 0 | 0 |
| Health-based failover, Envoy defaults | 25.0% | 23.2% | 6.4% | 0 | 0 | 0 | 0.75 |
| Health-based failover, tuned to eject | 26.2% | 24.5% | 6.1% | 0 | 0 | 1.2% | 0.75 |
| Reactive autoscaling, cold pool, 3 min start | 76.0% | 74.6% | 3.7% | 0 | 0 | 28.3% | 0.54 |
| Reactive autoscaling, cold pool, 90s start | 80.9% | 79.7% | 1.8% | 0 | 0 | 32.5% | 0.54 |
| Warm overflow, no ladder | 76.4% | 75.1% | 3.7% | 0 | 0 | 30.1% | 0.57 |
| **This design** (warm overflow plus ladder) | **99.1%** | **99.4%** | 0 | 0.2% | 24.9% | 17.5% | 0.57 |

On target by window:

| Window | On-prem only | Health, tuned | Cold, 3 min | Cold, 90s | Warm, no ladder | This design |
| --- | --- | --- | --- | --- | --- | --- |
| Before the keynote | 99.5% | 99.3% | 99.9% | 100% | 99.4% | 100% |
| Keynote spike | 0% | 0.2% | 40.6% | 46.6% | 41.4% | 97.5% |
| Between spikes | 0% | 3.8% | 76.9% | 90.9% | 84.2% | 100% |
| Embargo spike | 0% | 3.8% | 92.3% | 99.2% | 90.0% | 99.5% |
| Long tail | 0% | 0.8% | 100% | 100% | 100% | 100% |

"On target" is the same as Phase 1: the request succeeded and its first token arrived within the target for its prompt size. A degraded request counts as on target if it met that target, which is why degraded share is its own column. Overflow replica-hours count every overflow replica from when it starts until it's removed. Owned hardware counts as already paid for. Runs without an autoscaler are billed for all 3 overflow replicas for the whole run.

## The setups

- **On-prem only:** the Phase 1 baseline, re-run alongside the others as a control. It matched Phase 1 within 0.1 points.
- **Health-based failover:** a priority load balancer modeled on Envoy. Base hosts are ejected after 5 failures in a row for 30 s, at most 10% of the pool at once. Traffic moves to overflow in proportion to how many base hosts are out, with Envoy's 1.4 overprovisioning factor. These are Envoy's documented defaults ([outlier detection](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto)). The tuned run lets it eject one host even though 10% of 3 rounds to zero. The defaults run left gateway timeouts out of the failure count, though Envoy's default mode counts them ([outlier detection overview](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier)). That was a mistake in the model, but it didn't change the result, since with 3 hosts nothing can be ejected either way.
- **Reactive autoscaling, cold:** the same spill trigger as this design, but the overflow pool starts with no replicas, gets no trickle traffic and no fallback. Replicas are added when demand goes over the spill line and take a fixed time to become ready. Giving it the same trigger isolates the effect of a cold pool. A typical autoscaler watching CPU or queue length would likely react later, not sooner.
- **Warm overflow, no ladder:** the same as the cold run, except one overflow replica stays up and gets trickle traffic. This isolates warm versus cold.
- **This design:** warm overflow plus fallback to base before the first token, plus the degradation ladder with a small-model pool.

The autoscaler is simulated. All overflow replicas run the whole time, and the gateway marks them up or down. A replica counts as billed from when it starts, not when it's ready. Cold start is 3 minutes by default. AWS measured 82s just to load weights and compile for a mid-sized model in vLLM, without counting node launch or image pull ([AWS containers blog, September 2026](https://aws.amazon.com/blogs/containers/fast-model-loading-for-ai-inference-on-amazon-eks)), so 3 minutes from a new node is a reasonable guess and 90s is a fast case. Scale-down waits 5 minutes of low demand, like the Kubernetes HPA default.

## What this shows

- **Health-based failover never fires.** With Envoy's defaults and 3 hosts, 10% of the pool rounds down to zero hosts, so nothing can be ejected. The failures here are requests timing out in a queue. Envoy does count those by default, but with no host allowed out the count has nothing to act on. Even tuned to eject, it moved 1.2% of tokens. The hosts were never broken. They were busy, and health checks don't see busy.
- **A cold pool arrives after the damage.** The keynote spike was only 40.6% on target with a 3-minute cold start. Cutting cold start in half only lifted that to 46.6%, because the first minutes of a spike are where the damage happens and even 90 seconds is most of that.
- **On this curve, warm versus cold made almost no difference.** Without the ladder, warm overflow was 76.4% on target against 76.0% for cold. That isn't because warmth doesn't matter. The run-up crossed the spill line, so the "cold" pool had a replica up before the keynote. The launch-day curve couldn't test warm versus cold, so it was re-run on a sharp spike (below).
- **The ladder is what covers a spike bigger than both pools.** This is where most of the gain on this curve comes from. The keynote peaks at about 10,600 tokens/s. The base and overflow pools together carry about 6,000 at their spill lines. In the chart below, spill alone (overflow always up) was 44.5% on target during the keynote. With the ladder it was 99.2%.
- **Shedding was rare.** 5 requests got a 429, all low priority, all while the overflow pool was still scaling up and queueing.
- **Provisioning.** This design used 0.57 overflow replica-hours against 0.75 for an overflow pool left on all event, a quarter less, while serving more requests on target. The warm replica is a standing cost: one replica up around the clock. That's the price of being ready for a spike nobody scheduled.

![Spill alone vs spill with the ladder](../results/phase-3-ladder.png)

## Sharp spike: warm versus cold

The same curve without the run-up: 1.5 requests/s, well under the spill line, until the keynote, then straight to the spike (`curves/sharp-spike.csv`). Nothing warms a cold pool ahead of time.

| Setup | On target | High priority on target | Failed | 429 | Degraded | Overflow replica-hours |
| --- | --- | --- | --- | --- | --- | --- |
| On-prem only | 19.1% | 18.1% | 7.3% | 0 | 0 | 0 |
| Cold pool, 3 min start | 47.5% | 45.1% | 4.4% | 0 | 0 | 0.46 |
| Warm overflow, no ladder | 68.8% | 68.3% | 3.6% | 0 | 0 | 0.56 |
| **This design** | **98.3%** | **99.6%** | 0 | 0.5% | 25.9% | 0.56 |

| Window | On-prem only | Cold | Warm, no ladder | This design |
| --- | --- | --- | --- | --- |
| Before the keynote | 100% | 100% | 100% | 100% |
| Keynote spike | 2.8% | 2.9% | 43.0% | 95.4% |
| Between spikes | 0% | 63.3% | 72.6% | 100% |
| Embargo spike | 0% | 38.9% | 65.5% | 99.8% |
| Long tail | 0% | 100% | 100% | 100% |

- **Here warmth matters.** During the keynote the cold pool did no better than on-prem only (2.9% against 2.8%), because its first replica came up about when the spike ended. The one warm replica took 43.0% of keynote requests to on target, at a cost of about 0.1 replica-hours more.
- **It's still the ladder that gets the spike to target.** One warm replica can't carry a spike three times the size of the base pool on its own. Warm overflow buys the first minutes. The ladder covers what's left until the other replicas are up.

![Sharp spike: warm vs cold](../results/phase-3-sharp.png)

## Changes during this phase

The first runs turned up four problems. Each fix has a test.

- **Spill turned off every other request at the start of a spike.** Turning spill off only checked that the slow (2-minute) window was under the off line. Early in a run, before that window has filled, it always reads low, so spill flipped on and off with each request. Turning off now also needs the fast rate to be under the spill line.
- **What looked like flapping at normal load wasn't.** The 10-second window crossed the spill line during the run-up to the keynote. Measured in tokens, the 2.5 requests/s run-up is 3,200 to 3,400 tokens/s, which is above the spill line of 2,987. Spilling there is correct: it's the point of a line below X. A 30-second fast window gave the same latency with slightly less traffic on overflow (40.1% of tokens against 43.6%), so the default is now 30 s.
- **The first ladder degraded too much.** Once degraded, every low-priority request went to the small model, even ones the overflow pool had room for. 38.9% of requests were degraded. Now only the excess that neither pool can take at its spill line is degraded: 17.4% with the overflow pool fully up.
- **High priority wasn't protected while the overflow pool scaled.** Base took requests first come, first served, so high-priority requests overflowed onto the one warm replica and queued behind it. With the autoscaler on, high priority was only 80.2% on target. While degraded, base now keeps room for high-priority demand first, and low priority gets what's left. High priority went to 99.4%.

## What was built

- **Spill trigger:** fast (30 s) and slow (2 min) windows on demand in tokens/s, plus the guard that polls each base replica's `/metrics` every 250 ms.
- **Trickle:** 1 in 50 requests goes to overflow while spill is off.
- **Sticky conversations:** a conversation stays on the pool it started on, keyed by an `X-Conversation-ID` header, for 10 minutes after its last turn.
- **Fallback to base:** if the overflow pool can't start a request (refused, 5xx or timeout before any output), it's retried once on base, if the base pool has headroom below X and fallbacks are under 10% of recent requests.
- **Degradation ladder:** degrade starts when demand would push the overflow pool past its own spill line. Low-priority requests in the excess go to the small-model pool, or get a 128-token output cap if there's no small pool. If the pool they'd land on is already queueing, they get a 429 with a `Retry-After` of 2 to 5 seconds. High priority is never degraded or shed.
- **Alerts:** Prometheus rules for each alert in the design doc, in `deploy/prometheus/alerts.yml`.
- **Provisioning meter:** `scripts/compare.py` builds the tables above from the run CSVs and counts overflow replica-hours. Cost is compared in replica-hours, not dollars, because every team prices GPUs differently.

## Limits

- **The small-model pool is made up.** Its latency settings guess at a model about a quarter the size, and it was never soak-tested. The ladder's results lean on it: during the keynote it carried most degraded traffic and stayed on target. A real small model with less headroom would push more requests to the token cap or to 429. This needs its own soak test before the ladder numbers mean much.
- **The overflow pool tops out at 3 replicas.** A real cloud pool would keep scaling, so degrade would start later or not at all.
- **No batch traffic.** The traffic mix is all chat, so deferring batch work is out of scope. It's parked in [next-steps.md](next-steps.md).
- **Sticky conversations aren't exercised.** The load generator sends single requests, not conversations. The code is tested here, and Phase 5 exercises it with sessions.
- **Two curves, one seed.** The two curves already gave very different answers for the cold pool. Other shapes would move the numbers again.
- **Runs shared a machine.** Up to five ran at once on separate simulators. The on-prem control run matching Phase 1 suggests that didn't skew results.

## Hypotheses

From [design.md](design.md):

- **H1, better on target than setups 1 to 3:** supported here. 99.1% against 25%, 26% and 76%.
- **H2, cheaper than scheduled pre-scaling:** partly. It used a quarter fewer overflow replica-hours than leaving the pool up for the whole event. A tightly timed schedule could come close, but someone has to know the timing, and this run needed none.
- **H3, warm reaches target faster than cold:** supported on the sharp spike (43.0% against 2.9% on target during the keynote, without the ladder). Not shown on the launch-day curve, because its run-up warmed the cold pool too. Whether warmth matters depends on whether anything crosses the spill line before the spike.
- **H4, degradation keeps high priority on target with fewer 429s:** supported, with the small-pool caveat above. High priority was 99.4% on target with 5 requests shed.

The code, scripts and result files behind this phase are in a private repo. If you'd like access, just ask.
