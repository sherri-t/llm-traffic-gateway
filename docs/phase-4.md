# Phase 4: the event that runs long, and the backup that breaks

Two things break real spillover setups: an event that runs longer than anyone planned for, and a backup pool that isn't there when it's needed. This phase tests both.

- **Long event.** This design held 99.5% of requests on target for 45 minutes at 1.5x X with nobody touching it. When a scheduled pre-scale ended at 20 minutes, a third of all requests for the rest of the event were downgraded to the small model. Without the ladder to catch them, only 2.2% were on target.
- **Provisioning.** Over-provisioning keeps the overflow pool at peak size the whole time. This design keeps one replica warm, adds the rest when demand calls for them and gives them back after. On a launch-day run with quiet time around it, it used 1.06 overflow replica-hours against 1.75, with 98.0% of requests on target.
- **Overflow down.** The first runs failed 11 to 13% of requests, because the gateway kept sending traffic to a dead pool. After the fix, 0.7% failed, and the alert fired 85 seconds after the pool died, more than two minutes before the keynote.
- **Overflow slow.** Nothing failed, but only 87.9% of requests were on target, the worst result in this phase. Retrying clients made the keynote worse.
- **Overflow hung.** With the warm overflow replica stuck (connections accepted, nothing sent back), 92.8% were on target and 201 requests waited 2 minutes before falling back. A deadline on the first token brought that to 96.9%, with no cost when nothing is broken. It took three tries to get there without hurting a busy pool.

All numbers are simulated. The alert times are real Prometheus evaluations of the shipped rules against simulated runs.

## The event that runs long

`curves/long-event.csv`: 2 quiet minutes, then demand holds at about 5,400 tokens/s (1.5x X) until the run ends 45 minutes later. Both pools together carry that at their spill lines once all 3 overflow replicas are up.

| Setup | On target | High priority on target | Failed | Degraded | Degraded after minute 20 | Overflow replica-hours |
| --- | --- | --- | --- | --- | --- | --- |
| This design | 99.5% | 99.5% | 0 | 4.2% | 3.0% | 2.17 |
| Scheduled pre-scale, ends at minute 20 | 99.9% | 99.9% | 0 | 20.6% | 34.3% | 1.00 |
| Scheduled, no ladder once the window ends (first run) | 44.0% | 43.7% | 3.1% | 1.0% | n/a | 1.00 |

No run had a 429.

| Window | This design | Scheduled | Scheduled, no ladder |
| --- | --- | --- | --- |
| Quiet start | 98.7% | 100% | 100% |
| Spike, first 3 minutes | 97.0% | 99.9% | 99.9% |
| Minutes 5 to 20 | 99.9% | 99.8% | 99.7% |
| Minutes 20 to 45 | 99.6% | 100% | 2.2% |

![Long event](../results/phase-4-long.png)

- **This design needed nobody.** One warm replica took the start of the spike. The other two were ready 3 minutes later and stayed up for as long as demand did. The Long spill alert fired at minute 32 (its threshold is 30 minutes of spill), which is a note for whoever pays the bill, not a call to action.
- **The schedule was fine until the window closed.** It had all 3 overflow replicas booked from the start, so for 20 minutes it did as well as this design. Then the overflow pool went away and the event didn't.
- **The ladder hid the failure from the latency numbers.** Every request still met its target, but after minute 20 a third of all requests, and half of low-priority ones, got the small model instead of the real one. The Degraded alert fired at minute 21 and stayed on until the end. That's the ladder doing its job, and it's why degraded share gets its own column and its own alert. Judged on latency alone, the schedule looks fine.
- **Without the ladder it's a cliff.** The first run of the schedule used the gateway from before this phase's fix, which sent everything to base once the overflow pool was gone, with no ladder. After minute 20, 2.2% of requests were on target. That's what a plain scheduled setup looks like when the event runs long.
- **The schedule used less, and that's the trap.** It used 1.00 replica-hours against 2.17, because it stopped paying when it stopped serving. A schedule long enough to cover the event would use about the same as this design, but someone has to know how long the event will run. That's the guess this design removes.
- **Big caveat: the small pool carried a lot here.** After the window closed, one simulated small-model replica took about 2,400 tokens/s for 25 minutes and stayed on target. Its settings are a guess (see Limits). A real small model would more likely fill up and start shedding, so the "no ladder" row is closer to what to expect from the schedule than the 100% is.

### Over-provisioning instead

The simplest way to never be caught short is to keep the overflow pool at the size the peak needs, all the time. To show what that buys, the launch-day curve was run with 5 quiet minutes before it and 20 after (`curves/event-cycle.csv`), long enough to watch this design scale up and back down. The over-provisioned line isn't a separate run. It's the peak, 3 replicas, held for the whole run.

![Provisioning](../results/phase-4-provisioning.png)

| Setup | Overflow replica-hours over the 35-minute run |
| --- | --- |
| Over-provisioned for the peak | 1.75 |
| This design, measured | 1.06 |

This design held 98.0% of requests on target (98.9% of high priority) on this run.

- **The gap is the quiet time.** Over the spikes both lines sit at 3. Everywhere else the over-provisioned pool is paying for 2 replicas that nothing is using. The longer the quiet stretches, the wider the gap, so how much it matters depends on each team's traffic. That's left to the reader on purpose.
- **This design gives capacity back slowly, on purpose.** It held 3 replicas for about 5 minutes after the embargo spike and stepped down one replica every 5 minutes. Scaling down too eagerly would mean a cold start if demand came back.
- **It starts paying before it's ready.** Replicas count from when they start, and the first extra one started 70 seconds before the keynote, during the run-up.

Replica-hours, not dollars, because every team prices GPUs differently and runs a different number of events. The owned pool isn't counted, since it's paid for either way.

## The overflow pool fails

All on the launch-day curve, with the full design. Replicas were killed partway through the run, so connections are refused from then on.

| Setup                                 | On target | High priority on target | Failed | 429 | Degraded |
| --- | --- | --- | --- | --- | --- |
| Phase 3, nothing broken (reference)   | 99.1% | 99.4% | 0 | 0.2% | 24.9% |
| Down at 120s, before the fix          | 86.4% | 79.5% | 12.9% | 0 | 24.9% |
| Down at 120s                          | 98.7% | 99.1% | 0.7% | 0 | 35.0% |
| Down at the keynote                   | 98.8% | 98.9% | 0.7% | 0 | 33.7% |
| Down at the keynote, no retry on base | 96.7% | 97.0% | 2.5% | 0 | 32.1% |
| Slow, 3x latency, all run             | 87.9% | 92.7% | 0 | 1.2% | 26.9% |

![Overflow down or slow](../results/phase-4-failures.png)

![Alert timeline](../results/phase-4-alerts.png)

- **The first runs found a real gap.** The spill trigger is utilization-based, and that's still right. But which overflow replicas can take traffic is a health question, and the gateway wasn't asking it. It kept sending spilled requests to a dead pool, and once the retries on base hit their 10% cap, the rest failed. 12.9% of all requests, and only 79.5% of high priority on target.
- **The fix is standard outlier detection, only for overflow.** An overflow replica that refuses connections or returns server errors 3 times in a row is taken out of rotation for 30 seconds. It's the same idea as Envoy's consecutive gateway failures, and in production Envoy or the inference gateway in front of the pools would do this, not this code. What's specific to this design is where it applies. Trickle requests still go to an ejected replica as probes, so a pool that comes back gets noticed. A 429 doesn't count, because the guard and the ladder already handle a busy pool. The base pool is never ejected this way. When to spill stays a utilization decision.
- **With the pool gone, the ladder takes over.** Degraded requests went from 25% to 35%, as the small-model pool took the traffic overflow would have. Failures dropped to 0.7%, almost all in the seconds before ejection.
- **The alert fires before the spike needs the pool.** With overflow killed at 120s, Overflow not warm fired at 205s, 140 seconds before the keynote. That's the point of the trickle: the backup is tested all the time with real traffic, so you find out it's broken before you depend on it.
- **Retry on base is worth having, but it isn't the main defense.** Without it, failures were 2.5% instead of 0.7%. Ejection did most of the work. The retry covers the gap before a replica is ejected.
- **A slow pool is harder than a dead one.** Nothing fails, so nothing is ejected. The guard sees overflow replicas queueing, the ladder degrades and then sheds, and on-target drops to 87.9%. The slow-trickle half of the alert fired at 240 s, before the keynote, but only for 45 seconds. Once spill starts, overflow is busy, and slow-because-busy can't be told apart from slow-because-broken with this rule.

### Clients that retry

These runs use clients that retry a 429 up to 3 times. 70% wait for Retry-After (2 to 5 seconds with jitter). The other 30% ignore it and retry at once. The slow-overflow run was repeated without retries to see what they cost.

| Slow overflow | Requests sent | 429s the gateway issued | Users who ended with a 429 | On target | Keynote on target |
| --- | --- | --- | --- | --- | --- |
| Clients don't retry | 3,277 | 87 | 87 | 89.0% | 86.7% |
| Clients retry | 3,513 | 275 | 39 | 87.9% | 81.9% |

Retries got more users an answer in the end: 39 were turned away instead of 87. The cost was 7% more requests arriving at the worst moment, 3 times as many 429s, and keynote on-target dropping by 5 points for everyone else. That's a mild retry storm. The jitter on Retry-After is doing its job for patient clients. Impatient ones are the reason shedding needs a cap per client in production, which is parked in [next-steps.md](next-steps.md).

## Slow and hung replicas

Outlier detection covers a replica that's down. Most production stacks also cover one that's stuck: a request timeout turns it into a failure, and Envoy counts timeouts toward ejection. What's awkward for LLMs is picking the timeout. A response can stream for minutes, so the deadline has to be on the first token, not the whole request. A long prompt is slow to start without anything being wrong. And a replica can be late just because it's busy.

The gateway now gives each streaming request sent outside the base pool a first-token deadline of 3s plus 2s per 1,000 prompt tokens. That's about 4s for a short prompt and 15s for the longest. Nothing reaches the client until the first token does, so a request that misses it is cancelled and can still fall back to base, and the miss counts toward ejection. The exception is a replica whose own metrics show a queue. That one is late because it's busy, so its request is left to finish and nothing is counted.

All on the launch-day curve with retrying clients, except the nothing-broken pair, which uses the Phase 3 clients so it compares with Phase 3.

| Setup | On target | High priority on target | Failed | Keynote on target |
| --- | --- | --- | --- | --- |
| Nothing broken, no deadline | 98.9% | 99.3% | 0 | 96.8% |
| Nothing broken, with deadline | 99.0% | 99.6% | 0 | 97.6% |
| Warm overflow replica hung, no deadline | 92.8% | 94.6% | 0 | 86.7% |
| Warm overflow replica hung, with deadline | 96.9% | 97.5% | 0.4% | 96.2% |
| Whole overflow pool slow (3x), no deadline | 87.9% | 92.7% | 0 | 81.9% |
| Whole overflow pool slow (3x), with deadline | 87.9% | 91.1% | 0.1% | 82.0% |

![Hung replica](../results/phase-4-hung.png)

- **A hung replica is quiet without a deadline.** Nothing failed. 201 requests sat for the full 2-minute response timeout, then fell back to base and succeeded. Least-outstanding-requests moved new traffic off the replica once its stuck requests piled up, which is why it wasn't worse. Overflow not warm fired at 240 s, from those timeouts.
- **With the deadline it looks like a dead replica.** Misses were cut off after a few seconds and retried on base, the replica was ejected after 3 in a row, and the trickle kept probing it. Keynote on-target went from 86.7% to 96.2%. The alert fired at 125 s, nearly two minutes earlier.
- **Nothing broken, nothing changed.** No request missed the deadline in the healthy run. The 0.1 point difference is noise.
- **A whole slow pool is still the hard case.** The deadline didn't help or hurt there. Most late requests came from replicas with a queue, so they were left alone, and the guard and ladder did what they did before. Telling slow-because-broken from slow-because-busy across a whole pool needs a different signal (see Limits).

It took three tries to get there, and the first two failures are the useful part:

- **Version 1, every miss counts toward ejection.** With nothing broken, 98.3% were on target (98.0% of high priority). The one warm overflow replica got a queue during the keynote run-up, missed the deadline 19 times and was ejected 6 times, taking away the capacity the spike needed.
- **Version 2, misses on a busy replica don't count but are still cancelled.** With the whole pool slow, 83.6% were on target (78.8% of high priority) and 3.4% failed. Requests that would have arrived late were cut off instead, and once the 10% fallback budget was used up they failed.
- **Version 3, a busy replica is left alone.** The version in the table above. No cost when healthy, the hung replica fixed, the slow pool unchanged.

Version 1 is the textbook cascade: ejecting a replica for being slow under load moves its load to the others and makes them slower. Envoy limits it with a cap on how much of a cluster can be ejected. Here, the replica's own queue says whether it's busy, so the gateway can tell the two cases apart instead.

## Changes during this phase

- **The Overflow not warm alert never fired in the first runs.** It only looked at failures while spill was off, and the launch-day run-up turns spill on before the keynote, so the condition kept resetting. It also counted requests by the pool that finally served them, so a trickle request that failed on overflow and was retried on base looked like a success. It now uses a new counter of every attempt a pool couldn't start, and fires on overflow failures whether spill is on or off.
- **New baseline: scheduled pre-scale.** The simulated autoscaler can act like a timetable: all overflow replicas up from the start, then down when the window ends, whatever the demand.
- **Provisioning chart.** `scripts/plot_provisioning.py` charts a run's overflow replicas (starting or ready) against the peak held the whole time. It reads the starting and ready replica series saved from Prometheus.
- **Retrying clients in the load generator.** A set share of clients ignore Retry-After. Who is impatient comes from each request, not the shared random stream, so the traffic itself is the same with retries on or off.
- **First-token deadline for replicas outside the base pool.** 3s plus 2s per 1,000 prompt tokens. A miss counts toward ejection unless the replica's metrics show a queue, and misses get their own counter. Tests for a hung replica, a healthy stream passing through untouched, a busy replica that times out, and a busy replica that answers late.
- **Fallbacks are no longer counted twice.** A request that fell back to base used to count against both pools. Overflow down at the keynote came in at 98.5% and 98.7% on target after the fix, against 98.7% before, with 0.7% failed in all three, so the table above stands.

## Limits

- **The small-model pool is still a guess.** It carried more of the load here than in Phase 3, so the caveat from [phase-3.md](phase-3.md) applies even more.
- **Hung is simulated as a server that never answers, metrics included.** A real stuck engine might still serve `/metrics` with a growing queue. The gateway would read that as busy and leave it alone. The fix would be a progress signal, such as generated tokens not going up while requests are running. Parked in [next-steps.md](next-steps.md), along with the whole-pool slow case.
- **The deadline only covers streaming requests.** A non-streaming request doesn't show its first token, so it only has the 2-minute response timeout.
- **Only answer text counts as a first token.** The gateway looks for `delta.content` (or `text`). A response that opens with reasoning tokens or a tool call has neither, so it would be held, miss the deadline and count against a healthy replica. No run here sends either, since the simulator and Llama don't produce them. A gateway in front of reasoning or tool-calling models would have to count those as output too.
- **The simulated autoscaler doesn't replace an ejected replica.** A real one would, after its own health checks.
- **One long event, one length.** 45 minutes is enough to show the schedule falling off. It says nothing about multi-hour events on real hardware.
- **Runs shared a machine.** Up to 5 ran at once, as in Phase 3.

The code, scripts and result files behind this phase are in a private repo. If you'd like access, just ask.
