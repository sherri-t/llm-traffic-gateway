# Phase 2: finding X

> X was re-measured on a real GPU in Phase 5, see [phase-5.md](phase-5.md#the-second-gpu-run). The numbers below are from the original placeholder settings.

The 3-replica base pool sustains about **3,500 tokens per second** (3 requests/s with this request mix) while every prompt size meets its latency target. Half a step higher, at 3.5 requests/s, the queue starts growing and short prompts blow through their target by almost 7x. The spill line goes at 0.85X, about **3,000 tokens per second**.

![Soak test results](../results/soak.png)

All numbers are simulated. They're the method and the shape, not real-hardware capacity. Phase 5 repeats this on a real GPU.

## Latency targets

There's no single TTFT target that works. A long prompt takes about 5 seconds to a first token on a quiet system just from reading the prompt, while a short one takes a third of a second. Trying to find a shared TTFT is meaningless. A single target would have to be so high as to provide no real feedback for a short chat or so low as to be unattainable for long prompts.

This is why the prompt sizes are divided into 3 categories, each with its own target: **twice what a quiet system delivers at p95**, rounded up. This is an engineering choice, and in the real world the values would be defined by a combination of business, product, and engineering, but the method makes it easy to switch around values for what works best. 

| Measure | Quiet system p95 (0.5 req/s) | Target |
| --- | --- | --- |
| TTFT, short prompts (150 to 400 tokens) | 0.35s | 0.75s |
| TTFT, medium prompts (800 to 2,000 tokens) | 1.63s | 3.5s |
| TTFT, long prompts (3,000 to 6,000 tokens) | 5.11s | 11s |
| Inter-token latency | 33ms | 70ms |

## Soak test

Each step holds a constant load for 6 minutes on a freshly started pool. The first minute is ignored as it is the warm-up period. 
For a step to pass, the following criteria must hold true over the remaining 5 minutes:
- no failed requests
- every p95 within target
- queue does not grow (median TTFT in the last third is no more than 1.5x the first third)

| req/s | Requests | Failed | TTFT p95 short (s) | Medium (s) | Long (s) | ITL p95 (ms) | Load (tokens/s) | Pass |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.5 | 149 | 0 | 0.35 | 1.63 | 5.11 | 33 | 593 | yes |
| 2 | 601 | 0 | 0.47 | 2.16 | 6.58 | 45 | 2,433 | yes |
| 2.5 | 755 | 0 | 0.51 | 2.44 | 6.84 | 48 | 2,999 | yes |
| 3 | 891 | 0 | 0.58 | 2.64 | 8.30 | 56 | 3,514 | yes |
| 3.5 | 1,056 | 0 | 4.96 | 6.06 | 12.46 | 61 | 4,092 | no, all TTFT targets missed, queue growing |
| 4 | 1,206 | 0 | 13.99 | 15.62 | 21.61 | 61 | 4,603 | no, all TTFT targets missed |
| 4.5 | 1,327 | 0 | 45.38 | 46.71 | 52.70 | 61 | 5,040 | no, all TTFT targets missed, queue growing |
| 5 | 1,463 | 0 | 87.02 | 88.99 | 94.95 | 61 | 5,844 | no, all TTFT targets missed, queue growing |

**X = 3,514 tokens/s.** The spill line is 0.85X = 2,987 tokens/s, which lines up with the 2.5 requests/s step.

## What this shows

- **The drop-off is sharp:** Between 3 and 3.5 requests/s, short-prompt p95 goes from 0.58s to 4.96s. There's no gentle slope that can trigger a timely alarm. This is why the spill line is intentionally set below X instead of exactly at it. There needs to be adequate time to offload traffic before a queue starts building up.
- **Short prompts suffer first:** Their target is the tightest, and once requests queue, they spend that tight time waiting. Users asking quick questions will notice the overload before anyone else.
- **Inter-token latency barely moves:** It levels off at 61ms, under target, at every overloaded step. Once a request is running it streams fine. The damage is all in the wait to start. Spill decisions should watch queueing and TTFT, not streaming speed.
- **Request rate doesn't reflect the load:** 1000 requests/s consisting of short, 200 token prompts is not the same load as 1000 requests/s made of long, 5000 token prompts. X is measured in tokens per second so the trigger still works no matter the prompt length.
## Limits

- **Resolution:** Steps are 0.5 requests/s apart, so the true X is somewhere between 3,514 and 4,092 tokens/s. Taking the last passing step is the conservative choice.
- **Steady state only:** Each step runs 5 measured minutes, which is enough to show whether the queue is stable. The simulator has no memory growth, fragmentation or logging pressure, so a longer soak would show nothing more. How long a real system has to hold X depends on the workload and is out of scope for this project.
- **Targets are a stand-in:** The 2x rule is intuitive and logical, not a rule that must be followed in real applications.

## Knock-on change

The launch-day curve from Phase 1 ran its normal traffic at 3 requests/s, which turns out to be X itself. That left no room for the spill line. Normal traffic is now 2 requests/s, the run-up to the keynote rises to 2.5 (the spill line), and the spikes are unchanged. The Phase 1 baseline was re-run with the new curve and the fixed load generator, see [phase-1.md](phase-1.md).

The code, scripts and data files behind this phase are in a private repo, and are available on request.
