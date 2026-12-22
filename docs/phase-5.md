# Phase 5: real numbers from one L40S

One rented L40S running vLLM 0.35.0 and Llama 3.1 8B Instruct, measured on December 19, 2026. All 4,839 recorded requests succeeded. The run scripts and setup steps are in the private repo.

## Where it landed

The settings this phase ended on:

- **Latency target:** short-prompt TTFT p95 of 1s, with 3.5s medium, 11s long and 70ms between tokens. 1s is below the mean and p90 of the fastest hosted models in AIMultiple's latency benchmark on short Q&A. See [Picking the target](#picking-the-target).
- **Traffic:** sessions on, so chat-style conversations where each turn carries the whole conversation so far.
- **Prompt weight:** a prompt token counts as 0.05 of an output token, from what each costs on the real L40S. See [Tuning spill for chat traffic](#tuning-spill-for-chat-traffic).
- **X:** 1,524 weighted tokens/s for the three base replicas (3 x 508), spill line 1,295. The second GPU run found where one real L40S stops holding the 1s target: it passes at 2.25 req/s and misses at 2.5. See [The second GPU run](#the-second-gpu-run).
- **Simulator flags:** 14ms prefill overhead, 0.093ms per prompt token, 21ms between tokens, slowdown factor 1.45. The small model is measured too, on Llama 3.2 3B Instruct: 12ms, 0.043ms per token, 10ms between tokens, slowdown 1.59.
- **Headline result:** on launch day, over three seeds, this design was 99.4% to 99.8% on target with 16% to 21% of requests degraded to the small model. On-prem only was 23% to 30%. The best setup without the ladder was 87.8% (one seed). See [The final reruns](#the-final-reruns).

Earlier decisions that were replaced along the way are summarized at the end, under [How it got there](#how-it-got-there).

## Calibration

The real GPU is much faster than the simulator's placeholder settings. It reads prompts about 9x faster and generates tokens about 30% faster, so the simulated results up to Phase 4 were for a much slower replica than a real L40S. With `--max-num-seqs 16`, that request cap is what fills up first, not the GPU.

![Calibration sweeps](../results/phase-5-calibration.png)

| Setting | Placeholder (Phases 1 to 4) | Measured on the L40S |
| --- | --- | --- |
| Prefill overhead | 30ms | 14ms |
| Prefill time per token | 0.8ms | 0.093ms |
| Inter-token latency | 30ms | 21ms |
| Slowdown with 16 requests running | 2.0x | 1.45x for the gap between tokens, 2.66x for short-prompt TTFT |

What a single request sees, one at a time:

| Prompt size | Real TTFT | Placeholder simulator TTFT |
| --- | --- | --- |
| 256 tokens | 0.04s | 0.24s |
| 2,048 tokens | 0.21s | 1.68s |
| 6,000 tokens | 0.57s | 4.84s |

Notes:

- **Token counts line up.** Llama's tokenizer turns the load generator's prompts into about one token per word, the same as the simulator counts them, plus about 35 tokens for the chat template. So the "gateway counts words, real X is in real tokens" problem from the plan is about 35 tokens per request, a few percent, not a real gap.
- **One slowdown factor isn't enough.** As the replica fills, the gap between tokens only grows 1.45x, but short prompts wait 2.66x longer for their first token, because they queue behind other requests' prefill. The simulator applies one factor to both. 1.45x is the suggested setting because it covers most of the time a request spends, but the simulator will make short prompts look a bit better under load than they really are.
- **Past 16 requests in flight, requests queue.** At 24 and 32 in flight, short-prompt TTFT jumps from under 0.1s to 2.8s and 5.9s, while the gap between tokens stays flat. That's the same cliff the simulator showed in Phase 2.
- **The GPU had plenty of room left.** KV cache use peaked at 14% with 16 requests running, and vLLM reported room for about 27 full 8,192-token requests. The cap of 16 is what limits this replica. vLLM's own default on this GPU is 256.

## Soak: X for one real replica

The same soak as Phase 2, through the gateway, on one replica, 6 minute steps.

| req/s | Requests | Failed | TTFT p95 short (s) | Medium (s) | Long (s) | ITL p95 (ms) | Load (tokens/s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0.2 | 64 | 0 | 0.08 | 0.21 | 0.46 | 25 | 251 |
| 0.4 | 130 | 0 | 0.08 | 0.22 | 0.61 | 27 | 538 |
| 0.6 | 177 | 0 | 0.09 | 0.21 | 0.61 | 26 | 712 |
| 0.8 | 231 | 0 | 0.10 | 0.22 | 0.59 | 26 | 918 |
| 1 | 295 | 0 | 0.20 | 0.33 | 0.63 | 29 | 1,242 |
| 1.25 | 356 | 0 | 0.20 | 0.36 | 0.62 | 30 | 1,549 |
| 1.5 | 460 | 0 | 0.27 | 0.36 | 0.66 | 32 | 1,961 |
| 2 | 601 | 0 | 0.80 | 0.69 | 1.40 | 35 | 2,493 |

The queue never grew at any step. Held to Phase 2's targets (0.75s short, 3.5s medium, 11s long), X would be 1,961 tokens/s at 1.5 req/s.

![Soak with Phase 2 targets](../results/phase-5-soak-phase2-targets.png)

Phase 2's rule of 2x a quiet system gets very strict on fast hardware. Redone on the L40S, it gives a 0.17s short-prompt target, and short prompts fail it at 1 req/s by 30ms, at a load where users would see a 0.2 second wait. That put X at only 918 tokens/s per replica. It was too strict to be useful, and the target moved to 1s, see [Picking the target](#picking-the-target).

## Checking the recalibrated simulator

One simulator with the new flags, put through the same calibration sweeps and the same one-replica soak, on December 19, 2026.

![Real L40S against the recalibrated simulator](../results/phase-5-compare-calibration.png)

**Most of it matches closely.** One request at a time, TTFT is within about 10% at every prompt size (0.58s against 0.57s at 6,000 tokens). The gap between tokens matches at every concurrency level, throughput matches (2.90 against 2.84 req/s with 16 in flight), and so does the queueing cliff past 16 (2.7s against 2.8s short-prompt TTFT with 24 in flight).

**Short prompts under load don't match, and that's what decides X.** On the real GPU, a short prompt's first token jumps from 40ms to about 75ms as soon as one other request is running, then creeps up to 93ms at 16. In the simulator it climbs smoothly from 39ms to 60ms. The real jump looks like a short prompt waiting its turn behind work already running on the GPU. The simulator's latency model scales smoothly with load, so it has no way to show a jump. Under the strict 0.17s target, that made the simulator overstate X by about 2x.

Raising the slowdown factor to 2.66 didn't fix it. It lined X up for the wrong reason and cut throughput about in half.

**Decision: keep 1.45, and take X from the real GPU instead of the simulator.** 1.45 gets capacity and the gap between tokens right, and that's what decides when replicas fill up and spill. Short-prompt TTFT in the simulator reads a bit optimistic under load, so simulated latency numbers look slightly better than real hardware would.

The gateway's X covers all three base replicas, and Phase 5 only measured one, so X for the pool is three times one replica. In the simulator, three replicas scaled at least evenly. On real hardware that's an assumption nobody measured.

## Picking the target

Every number here is from the same real L40S soak. Only the short-prompt target changes.

| Short-prompt TTFT p95 target | Where it comes from | X per replica |
| --- | --- | --- |
| 0.17s | 2x a quiet replica, the Phase 2 rule | 918 tokens/s |
| 0.25s | Akamai's State of AI Inference 2026, a vendor survey of what people say they need (64% say end-to-end responses within 250ms). Reading 250ms as time to first token is our interpretation, not theirs | 1,549 tokens/s |
| 0.75s | Phase 2's original target | 1,961 tokens/s |
| 1s | Below the fastest hosted models in AIMultiple's latency benchmark | at least 2,493 tokens/s |

X, and so whether spill is needed at all, depends more on the latency promise than on the hardware.

**The target picked is 1s for short prompts** (3.5s medium, 11s long, 70ms between tokens, as in Phase 2). [AIMultiple's LLM latency benchmark](https://aimultiple.com/llm-latency-benchmark) (updated November 12, 2026) puts the fastest hosted models at about 1.1s mean and 1.5 to 1.9s p90 to the first answer token on short Q&A, measured through OpenRouter. Holding our p95 to 1s is stricter than their mean and p90, which also leaves room for network time we don't measure. It's also the only one of these targets where the simulator's short-prompt blind spot doesn't matter: the real GPU's worst short-prompt p95 in the soak was 0.80s.

At 1s every soak step passed, up to 2 req/s, the highest the first run went. So X was only a lower bound until [the second GPU run](#the-second-gpu-run). The launch-day and sharp-spike curves were scaled up to match, about 2.13x the originals.

## Sessions

The load generator can now send conversations instead of independent requests. Each user sends a few turns, waits for each answer, thinks, and sends the next turn with the whole conversation so far. Turn counts are geometric with a mean of 3. Think times are log-normal with a median of 20s, the shape eventsim uses for the time between a user's events. Those numbers are made up, not measured. Follow-up turns are short questions (150 to 400 tokens), and a conversation ends before it would pass 7,600 tokens. Without sessions, the load generator sends exactly the same requests as before (checked against the old binary).

Sessions change the traffic in three ways:

- **Prompts grow.** Before the keynote, requests averaged 1,938 tokens with sessions against 1,190 without, and 91% of the tokens were prompt.
- **Spikes spread out.** Follow-up turns trail their first turn, so the keynote peaks lower (about 12 req/s against 19) and load stays higher afterward.
- **Load ramps up at the start.** A run starts with no conversations in progress, so the first few minutes are lighter than the curve. Real traffic wouldn't start from zero.

### A bug sessions turned up

Sticky conversations were built in Phase 3 but never exercised. With sessions they were, and the first design run had 9% of requests fail with a 404. A conversation degraded to the small-model pool got pinned there. Its next turn went to the small pool as a sticky turn, still asking for the big model's name, and the small pool refused it. The gateway now doesn't pin a conversation to the small pool, since degrading is only meant to last as long as the overload. There's a test for it (`TestSpillDoesNotPinSmallPool`). Every session result in this doc is from after the fix.

## Tuning spill for chat traffic

With sessions on and plain tokens, the Phase 3 ordering came back on the 1s target: on-prem only and health-based failover collapsed (about 28% on target on launch day), a cold pool recovered late, and this design stayed on target (100% on launch day, 99.4% on the sharp spike). Health-based failover still never fired, because the base replicas were busy, not broken.

But longer prompts made demand in tokens cross the spill line before the keynote, at about 5 req/s, while the base pool still had room. Warm overflow with no ladder sent that excess to its one warm replica, which queued, and dropped to 87.6% on target before the keynote had even started. The cause was how X counted load. On this GPU a prompt token costs about 0.093ms to read, while an output token takes about 21ms, so counting them the same makes long-prompt traffic look like much more work than it is.

The fix below is for chat traffic only. Mixed traffic, like chat plus one-shot API calls, would need its own lanes with their own rules. That's written up in [next-steps.md](next-steps.md#per-class-lanes) and isn't built.

### Picking the weight

The rule, set before any rerun: a prompt token counts for what it costs the GPU next to an output token, from the real L40S calibration.

- Reading a prompt token: 0.093ms (the prefill fit).
- Generating an output token with 16 requests in flight: the gap between tokens was 30.8ms, shared by 16 requests, so about 1.9ms of GPU each.
- 0.093 / 1.9 = 0.048, rounded to **0.05**. One prompt token counts as a twentieth of an output token.

Counting by how long each token holds one of the 16 slots would give a much smaller weight, about 0.003. I didn't use that, because it would leave the gateway nearly blind to long pasted documents, and on real hardware a long prefill also slows every other request running next to it.

The gateway takes it as a setting (`-prompt-weight`). Re-scoring the real L40S soak at 1s gives X = 456 weighted tokens/s per replica, still a lower bound. For three replicas that's **1,368**, spill line 1,163.

![Real L40S soak, weighted](../results/phase-5-soak-1s-weighted.png)

The traffic curves didn't change, only the unit the gateway counts in. On-prem only and health-based failover don't use X, so their results don't change.

### Results with the weight, sessions on

Launch day:

| Setup | On target | Plain tokens | Degraded | Overflow replica-hours |
| --- | --- | --- | --- | --- |
| On-prem only | 27.8% | 27.8% | 0 | 0 |
| Reactive autoscaling, cold pool, 3 min start | 85.1% | 81.5% | 0 | 0.54 |
| Reactive autoscaling, cold pool, 90s start | 84.4% | 89.8% | 0 | 0.54 |
| Warm overflow, no ladder | 83.1% | 79.3% | 0 | 0.58 |
| This design | 99.8% | 100% | 20.0% | 0.58 |

Sharp spike:

| Setup | On target | Plain tokens | Degraded | Overflow replica-hours |
| --- | --- | --- | --- | --- |
| On-prem only | 29.5% | 29.5% | 0 | 0 |
| Cold pool, 3 min start | 68.5% | 65.2% | 0 | 0.45 |
| Warm overflow, no ladder | 80.8% | 68.9% | 0 | 0.55 |
| This design | 99.9% | 99.4% | 21.1% | 0.55 |

This design turned away 9 requests with a 429 on launch day (0.1%) and 3 on the sharp spike. Nothing else failed.

![Launch day with the weight](../results/phase-5-1s-launch-weighted.png)

### What changed

- **Spilling before the keynote stopped hurting.** Warm overflow without the ladder was 99.2% on target before the keynote, up from 87.6%. Traffic still leaves the base pool in the 90 seconds before the keynote, 20% to 34% of requests against 47% to 64% with plain tokens. That step of the curve sits right at the spill line on purpose, and sessions push it a bit over.
- **Much less degrading outside the spikes.** For this design, the share of requests degraded went from 21% to 4% before the keynote, 29% to 14% between the spikes, and 14% to 1% in the long tail. During the keynote it stayed about the same (50% and 51%), which is when the ladder is supposed to work. Across the run, 27.6% of low-priority requests were degraded, down from 44.3%.
- **Cheaper.** Overflow replica-hours went from 0.65 to 0.58 on launch day and 0.56 to 0.55 on the sharp spike.
- **Warm against cold is back.** On the sharp spike, warm overflow beat a cold pool by 12 points (80.8% against 68.5%), and by 31 during the keynote itself (49.6% against 18.9%). That's close to what Phase 3 showed on its placeholder settings.
- **Not everything moved the right way.** The 90s cold pool did worse with the weight (84.4% against 89.8%). Spill now starts later, so a cold pool gets its first replica later too. With one run each, some of these few-point gaps could be noise.
- **The ladder still carries the spikes.** About half of keynote requests are degraded either way, and the small model is still a guess.

## Two checks in simulation

Before the second GPU run, a review turned up two gaps that could be closed without a GPU.

### Counting the output a request gets, not what it asks for

With the prompt weight, output is about two thirds of what the gateway counts for a request, where it used to be about a tenth. The gateway counts the output a request asks for (`max_tokens`). In every run so far the load generator pinned the answer to exactly that size, so asking and getting were the same thing. Real clients often ask for far more than they get, and then the gateway overcounts and spills early.

To test it, the load generator can now ask for more than it gets. It sends `max_tokens` at a multiple of the drawn size and stops pinning the length, so the simulator picks each answer's length from its own built-in spread. At 4x, answers come out averaging about what they were before, so the load is about the same and only the ask changes. The 4x isn't from a source. Real ratios need real traffic logs.

The fix is a gateway option, `-learn-output`. It keeps a running ratio of tokens generated to tokens asked for, over roughly the last 100 responses, from the usage report at the end of each response. Each new request's `max_tokens` counts at that ratio. It's off by default and there's a test for it (`TestDemandLearnsOutputRatio`).

Launch day, sessions, weight 0.05, this design:

| Run | On target | Sent to the small model | Stayed on base | Overflow replica-hours |
| --- | --- | --- | --- | --- |
| Ask equals answer (the run above) | 99.8% | 19.8% | 53% | 0.58 |
| Ask 4x, counting the ask | 100% | 60.5% | 19% | 0.73 |
| Ask 4x, counting with the running ratio | 100% | 23.4% | 48% | 0.61 |

Counting the ask, 45% of requests were sent to the small model before the keynote had started. With the ratio it was 5%, against 3% when the ask equaled the answer. Answers in the ratio run came out a bit longer on average (175 tokens against 163), which is most of what's left of the gap. On-prem only on the same traffic was 27.0% on target.

For these runs the conversation cap was lowered from 7,600 to 7,000 tokens so the bigger asks fit the model's context. Degraded requests are now counted from the gateway's own routing reason, since comparing an answer's length with its ask stops working once answers can be shorter.

### Clients that give up

On-prem only never recovers after the keynote in these runs. First tokens take 18 to 25s until the run ends, and no client ever gives up. The worry was that the 27.8% is mostly a backlog that real users wouldn't sit through.

The load generator can now abandon a request that hasn't started answering after a set time, and the conversation ends there. With 30s, which is a made-up number:

| Launch day, sessions | On target | Gave up |
| --- | --- | --- |
| On-prem only, nobody gives up (the run above) | 27.8% | 0 |
| On-prem only, give up after 30s | 32.3% | 1.2% |
| This design, give up after 30s | 100% | 0 |

It barely matters at 30s, because most waits are under that. Only 72 of 2,292 conversations were abandoned, and on-prem only was still at 0% on target between the spikes and through the embargo. The long tail recovered a little (28% on target against 6%). A shorter limit would change more, but there's no source for one. So the on-prem result isn't a side effect of patient clients.

## The second GPU run

December 20, 2026, on one rented L40S again. vLLM 0.35.0, Llama 3.1 8B Instruct, plus Llama 3.2 3B Instruct for the small model. It measured four things: the real ceiling at the 1s target, what a prompt token really costs, what prefix caching is worth, and a real small model. Every part ran and no request failed. Scored with the 1s targets.

### X is no longer a lower bound

The normal mix, with the first run's steps in front of the new ones:

| req/s | TTFT p95 short (s) | Medium (s) | Long (s) | ITL p95 (ms) | Pass |
| --- | --- | --- | --- | --- | --- |
| 1.5 | 0.27 | 0.36 | 0.66 | 32 | yes |
| 2 | 0.80 | 0.69 | 1.40 | 35 | yes |
| 2.25 | 0.88 | 1.05 | 1.32 | 36 | yes |
| 2.5 | 1.96 | 2.26 | 2.27 | 35 | no |
| 2.75 | 5.56 | 5.81 | 6.02 | 36 | no |
| 3 | 17.98 | 17.91 | 17.18 | 37 | no |
| 3.5 | 86.05 | 81.63 | 85.15 | 37 | no, queue growing |

![Normal mix on the real L40S, both runs](../results/phase-5b-soak-normal.png)

The last passing step is 2.25 req/s. **X for one replica is 2,834 plain tokens/s, or 508 with prompt tokens at 0.05.** The lower bound it replaces was 2,493 and 456, so the real number is about 11% higher. Past it the wait climbs fast: 2s at 2.5 req/s, 18s at 3, and at 3.5 the queue never stops growing. That's the same cliff the simulator showed in Phase 2, on real hardware.

For three replicas that makes X **1,524** weighted tokens/s and the spill line 1,295, still assuming three replicas scale evenly.

### The 0.05 weight holds up

If weight x prompt + output is the right way to count load, one X should describe every mix. Three mixes were soaked until they failed:

| Mix | Prompt share | Last passing step | First failing step |
| --- | --- | --- | --- |
| Normal | 86% | 2.25 req/s | 2.5 req/s |
| Outputs 3x longer | 67% | 0.8 req/s | 1 req/s |
| Conversations, caching off | 91% | 1.75 req/s | 2.5 req/s |

Each mix's real limit is somewhere between its last passing step and its first failing one. A weight fits if those ranges overlap for all three:

| Weight | Normal | Outputs 3x longer | Conversations | Overlap |
| --- | --- | --- | --- | --- |
| 0 (ignore prompts) | 385 to 438 | 396 to 516 | 271 to 374 | no |
| 0.003 (slot time) | 393 to 446 | 398 to 519 | 279 to 386 | no |
| 0.02 | 434 to 490 | 411 to 537 | 326 to 453 | yes |
| **0.05** | 508 to 570 | 435 to 569 | 408 to 570 | yes |
| 0.1 | 630 to 701 | 474 to 623 | 544 to 767 | no |
| 1 (plain tokens) | 2,834 to 3,074 | 1,181 to 1,586 | 3,006 to 4,301 | no |

Any weight from 0.008 to 0.094 fits all three, and 0.05 sits in the middle. At 0.05 all three mixes fail at the same load, about 570. Plain tokens don't fit: the long-output mix fails at about half the plain tokens/s the others carry. Ignoring prompts doesn't fit either. The steps are coarse, so this narrows the weight to a range, it doesn't pin it.

A second check, five fixed prompt and output sizes with all 16 slots busy:

| Prompt | Output | req/s | Prompt tokens/s | Output tokens/s |
| --- | --- | --- | --- | --- |
| 256 | 256 | 2.53 | 738 | 649 |
| 1,024 | 64 | 5.62 | 5,947 | 359 |
| 1,024 | 512 | 1.10 | 1,167 | 564 |
| 2,048 | 256 | 1.65 | 3,430 | 422 |
| 6,000 | 256 | 0.88 | 5,335 | 226 |

The best single weight for these is 0.065. It isn't a clean fit (weight x prompt + output comes out between 574 and 747 across the rows), so one weight is an approximation, not a law. But it's the same size as 0.05, and well away from both 0.003 and 1. On the real GPU, reading prompts slows down everything running next to it, which the simulator doesn't show.

**The weight stays at 0.05.**

### Prefix caching

Conversations at three rates, on the same GPU, with caching off and then on:

| req/s | Caching | First turns, TTFT p95 (s) | Follow-up turns, TTFT p50 (s) | Follow-up turns, TTFT p95 (s) | ITL p95 (ms) |
| --- | --- | --- | --- | --- | --- |
| 1 | off | 0.50 | 0.23 | 0.64 | 34 |
| 1 | on | 0.48 | 0.10 | 0.14 | 29 |
| 1.75 | off | 0.81 | 0.26 | 1.02 | 40 |
| 1.75 | on | 0.47 | 0.11 | 0.23 | 30 |
| 2.5 | off | 3.99 | 0.89 | 4.74 | 47 |
| 2.5 | on | 1.26 | 0.12 | 1.77 | 36 |

With caching on, vLLM served 55% of all prompt tokens from the cache. Follow-up turns averaged about 2,300 prompt tokens and still got their first token in about 0.1s, the same as a short first turn. At 1.75 req/s the follow-up p95 dropped from 1.02s to 0.23s. Both settings pass at 1.75 req/s and miss at 2.5, but with caching the miss is much smaller (1.55s short-prompt p95 against 4.31s), so the real limit with caching is somewhere higher that these three steps don't resolve.

This was one replica, so every turn landed where its conversation's cache was. Across several replicas the benefit depends on sticky routing, which the gateway has. The simulated runs don't model caching at all, so they charge conversations more for their history than a real deployment with caching would. Read them as the worst case.

### A real small model

Llama 3.2 3B Instruct on the same GPU, measured the same way as the 8B:

| | Guess used so far | Measured |
| --- | --- | --- |
| Prefill overhead | 9ms | 12ms |
| Prefill time per token | 0.029ms | 0.043ms |
| Inter-token latency | 7ms | 10ms |
| Slowdown with 16 running | 2.0x | 1.59x |

![Small model calibration](../results/phase-5b-calibration-small.png)

With 16 in flight it served 5.64 req/s, about twice the 8B's 2.84. In the soak it held the 1s target through 4 req/s and missed it at 5 (1.05s), so one small replica's X is 4,724 plain tokens/s, or 911 weighted, against 2,834 and 508 for the 8B.

![Small model soak](../results/phase-5b-soak-small.png)

The guess was too fast by about a third on every latency. So the ladder results above lean on a small model that had more room than a real one would.

### What changes

- **X:** 1,524 weighted tokens/s for three replicas (3 x 508), spill line 1,295. Up from 1,368.
- **Prompt weight:** stays 0.05.
- **Small model:** 12ms, 0.043ms per token, 10ms between tokens, slowdown 1.59.
- **Curves:** unchanged. The traffic didn't change, only how well the capacity is known.

## The final reruns

Launch day again, on the final settings, with sessions on. Same four setups as before, and two more seeds for the two that matter most.

| Setup | On target | High priority on target | Degraded | Overflow replica-hours |
| --- | --- | --- | --- | --- |
| On-prem only, seed 1 | 27.7% | 25.4% | 0 | 0 |
| On-prem only, seed 2 | 29.7% | 29.2% | 0 | 0 |
| On-prem only, seed 3 | 22.8% | 23.0% | 0 | 0 |
| Reactive autoscaling, cold pool, 3 min start (seed 1) | 84.6% | 85.4% | 0 | 0.52 |
| Warm overflow, no ladder (seed 1) | 87.8% | 88.6% | 0 | 0.58 |
| This design, seed 1 | 99.8% | 99.8% | 16.5% | 0.58 |
| This design, seed 2 | 99.8% | 99.8% | 17.2% | 0.56 |
| This design, seed 3 | 99.4% | 99.4% | 21.4% | 0.56 |

On target during the keynote spike, the hardest window:

| Setup | Seed 1 | Seed 2 | Seed 3 |
| --- | --- | --- | --- |
| On-prem only | 11.7% | 18.5% | 8.0% |
| Cold pool, 3 min start | 40.8% | | |
| Warm overflow, no ladder | 52.2% | | |
| This design | 99.2% | 99.5% | 98.1% |

What I take from it:

- **The result held on the measured settings.** With the real ceiling and a real small model, this design is still above 99% on target on every seed. The earlier run on the guessed small model was 99.8%.
- **About the same amount of degrading.** 16% to 21% of requests went to the small model. The earlier run was 20.0%, and on the same seed it's now 16.5%. X went up by about a tenth, so a little more fits on the base pool.
- **The seeds agree where it matters.** This design moves by 0.4 points across seeds. On-prem only moves by 7, because once its queue builds up it never drains, and how early that happens depends on the traffic. Either way the gap between the two is 70 points or more, so one seed was enough to see it.
- **The slower small model didn't hurt.** It's about a third slower than the guess, and the degraded requests still came back on target.
- **429s.** This design turned away 9, 3 and 26 requests with a 429 (0.1%, 0.05% and 0.4%). Nothing else failed in any run.

The cold pool and no-ladder rows are one seed each, so treat gaps of a few points between those two as noise.

The files are in `results/phase-5/final/`.

These numbers are from a second pass. After the first one, a code review turned up bugs in the gateway, and two of them were in the path these runs use:

- **Trickle could take a turn of a pinned conversation.** Trickle was checked before sticky, so a follow-up turn that landed on the trickle slot went to overflow, and the conversation was then pinned there for the rest of its turns. That was 10 to 16 turns a run, plus 15 to 21 later turns that followed them, about 0.5% of requests. Sticky is checked first now, and the trickle waits for the next request that isn't pinned. In the reruns no follow-up turn was trickled.
- **The guard could go blind without saying so.** It read an error page or a missing metric as "nothing waiting". It doesn't any more, and the gateway reports how many replicas it can't read. In these runs it could read all of them the whole time.

Everything except on-prem only was rerun on the fixed code. On-prem only doesn't go through any of the changed code, so its rows are from the first pass. The first pass had this design at 99.8%, 99.9% and 99.3% with 16.3%, 17.5% and 21.1% degraded, the cold pool at 84.0% and no ladder at 87.6%, so the fixes moved nothing by more than the seeds do.

## How much a rerun varies

### The real GPU, twice

On December 20, 2026 the first run's measurements (calibration and the soak to 2 req/s) were run a second time, on a freshly rented L40S. Same vLLM 0.35.0, same model, same settings. RunPod handed out a different host (NVIDIA driver 595.112.07 this time, 595.112.13 the first). All requests succeeded again. This is the only repeat of a real-hardware measurement in the project, so it's what there is to say how close a rerun lands.

![First run against the repeat](../results/phase-5-repeat-calibration.png)

What it shows:

- **Token generation and capacity repeat within about 2%.** The gap between tokens, throughput with the replica full and the queueing past 16 all landed almost on top of the first run.
- **Reading prompts was about 10% faster the second time.** Long prompts got their first token sooner (0.52s against 0.57s at 6,000 tokens). Different host, same GPU model.
- **Tail latency near the limit moved the most.** At 2 req/s the short-prompt p95 was 0.65s against 0.80s, about 19% lower. The percentiles at the top of the soak are where a reproducer should expect the biggest differences.
- **X at the 1s target didn't change,** because both runs passed every step. It's still a lower bound.
- **X at strict targets did change.** Under the 2x quiet rule the repeat gives 1,242 tokens/s where the first run gave 918, because short prompts at 1 req/s came in at 0.16s against a 0.18s target, where the first run had 0.20s against 0.17s. A target that tight puts X at the mercy of a few hundredths of a second. That's one more reason the 1s target was the better choice.

The simulator settings stay on the first run's fit. The repeat's numbers are close enough that changing them wouldn't move the results.

### Simulated runs

On December 20, 2026 I reran three of the documented runs from scratch on the current code:

| Run | Documented | Rerun |
| --- | --- | --- |
| Phase 3, on-prem only: on target / high priority / failed | 25.0% / 23.2% / 6.4% | 25.0% / 23.2% / 6.4% |
| Phase 3, this design: on target / degraded / overflow replica-hours | 99.1% / 24.9% / 0.57 | 98.8% / 26.1% / 0.57 |
| Phase 5, this design, sessions, weight 0.05: on target / degraded / overflow replica-hours | 99.8% / 20.0% / 0.58 | 99.6% / 20.4% / 0.58 |

So for the simulated runs, "similar" means within about half a point on target and a point or two on degraded:

- **Without sessions,** the load generator sends exactly the same requests for the same seed. What differs is timing on the machine, which moves a few requests across a line.
- **With sessions,** each turn waits for the answer before it, so the traffic itself shifts a little with timing. Expect the same size of difference, maybe a bit more.

That check was made before the fixes described under [The final reruns](#the-final-reruns). The trickle fix only matters with sessions on, where it moved about 0.5% of requests to a different pool, so the earlier session tables in this doc should still land within the same half point or so. I didn't rerun them.

### Checking the load generator

The load generator has no unit tests, so this is the check that it measures what it says. vLLM keeps its own counters, and the first GPU run saved them after calibration and after the soak. For the soak, the difference between the two snapshots should match what the load generator wrote down:

| Soak on the real GPU | Load generator | vLLM's counters |
| --- | --- | --- |
| Requests | 2,799 | 2,799 |
| Prompt tokens | 2,948,500 | 2,948,500 |
| Generated tokens | 481,097 | 481,097 |
| Time between tokens, summed | 12,416s | 12,418s |
| Time to first token, summed | 507s | 499s |

The counts match exactly. Time to first token is about 3ms per request higher on the load generator's side, which is the gateway and the local connection in between. Calibration has 9 more requests on vLLM's side (2,049 against 2,040), which is the warm-up the calibration script throws away.

## Limits

- **One replica.** The first GPU run was repeated once, see [The real GPU, twice](#the-real-gpu-twice), but the second run wasn't. X for one replica also isn't a third of X for three, so this can't be compared directly with the 3-replica X of 3,514 tokens/s from Phase 2. It has to be compared with one recalibrated simulator.
- **The cap of 16 is a choice.** It keeps the comparison with the simulator clean, but it leaves most of the GPU unused. A real deployment would tune it.
- **Random prompts.** The prompts are random words, prefix caching was off in the first GPU run, and the simulator doesn't model caching at all. Real traffic with shared system prompts would do better. The second GPU run measured what caching is worth, see [Prefix caching](#prefix-caching).
- **No Prometheus or Grafana on the GPU runs.** This wasn't a tradeoff we weighed. It was never part of the plan, because the GPU runs had a narrow job: measure one vLLM replica so the simulator settings and X could come from real numbers. The gateway only ran as on-prem only during the soaks, so there was no spill for the dashboard or alerts to show. The spill and alert comparisons were rerun in simulation, where Prometheus does run. Everything ran as plain processes from a script, on a pod billed by the second, and the analysis only needs the per-request CSVs, vLLM's metrics saved after each stage, and its log. The cost is resolution. vLLM's log gives queue length and KV cache use every 10 seconds, which is enough for a soak but too coarse to see what the gateway's guard sees every 250ms.

## Next

The second GPU run and the seeds are done. What's left is in [next-steps.md](next-steps.md), starting with [per-class lanes](next-steps.md#per-class-lanes) for mixed traffic.

## How it got there

This phase started as a log, and some decisions changed along the way. The ones that were replaced:

- **The 2x quiet rule on real hardware.** Redone on the L40S, it gave a 0.17s short-prompt target and X = 918 tokens/s per replica, 2,754 for three.
- **That target made spilling pointless.** Phases 2 and 3 were rerun on it, with the curves scaled to match. The spike never overloaded the base pool: on-prem only was 99.9% on target, while spilling at X sent traffic away from a pool that had room, and the cold-pool and no-ladder runs dropped to about 84%. X was being set by a very strict target, not by capacity, which is what led to [picking a 1s target](#picking-the-target).
- **Plain tokens, then weighted tokens.** At 1s, X for three replicas was 7,479 plain tokens/s. With prompt tokens weighted at 0.05 it became 1,368, then 1,524 once the second GPU run found the real ceiling.
- **A higher slowdown factor.** 2.66, what short-prompt TTFT slowed down by with 16 in flight, was tried to make short prompts match. It made X line up by accident, failing on long prompts where the real GPU failed on short ones, and cut throughput with 16 in flight to 1.59 req/s against the real 2.84. So it was dropped.

The code, scripts and result files behind this phase are in a private repo. If you'd like access, just ask.
