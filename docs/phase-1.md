# Phase 1: on-prem only baseline
The base on-prem pool handles "average" traffic without issues, and fails during both spikes. 
It does not recover after the spikes end. The queue that was built up takes the remainder of the run to drain, and users arriving after the spike still need to wait over one minute for the first response token to arrive. 

![On-prem only during the launch-day spike](../results/onprem-only.png)

All numbers are simulated (see Setup). They show the shape of the problem, not real-hardware capacity.
### Reading the charts

The charts in every phase are intentionally built to use steps, not smooth lines. Each step is one 10-second bucket of requests, grouped by the request time. These charts are designed to show the speed of failure and recovery for each event, and smoothing would mistakenly show failures as a slow, gradual degradation, when in fact, the pools fail within a few seconds. This does create some noise in the data, since a 10-second bucket at normal load holds only about 20 requests, causing p95 to jump around when traffic drops.
## Results

| Window | Seconds | Requests | Failed | On target | p50 TTFT (s) | p95 TTFT (s) |
| --- | --- | --- | --- | --- | --- | --- |
| Before the keynote | 0 to 345 | 823 | 0.0% | 99.3% | 0.5 | 4.7 |
| Keynote spike | 345 to 480 | 1,107 | 13.8% | 0.0% | 72.4 | 119.1 |
| Between spikes | 480 to 612 | 342 | 0.0% | 0.0% | 91.2 | 113.8 |
| Embargo spike | 612 to 720 | 651 | 10.0% | 0.0% | 101.9 | 118.8 |
| Long tail | 720 to 900 | 354 | 0.0% | 0.0% | 75.2 | 107.9 |

"On target" means the request succeeded and its first token arrived within the target for its prompt size (0.75s short, 3.5s medium, 11s long, from [phase-2.md](phase-2.md)). TTFT is measured by the load generator for requests that succeeded. Failed requests waited more than 120 seconds without the backend starting them, so the gateway returned 504.

Over the whole run, 24.9% of requests were on target. Every one of them was sent before the keynote spike.
## What this shows

- **The damage outlasts the spike:** between spikes, even with normal load (2.5 requests/s), nothing fails but the median wait is still ~91s, with no requests coming in on target. The pool is too busy working off the keynote backlog. Any solution that only reacts to an already bad state is not going to fix the problem.
- **Outright failures do not include requests that are effectively failed:** Only 10 to 14% of spike requests failed completely. Most of the remaining requests "succeeded" after a minute or more. Realistically, nobody will wait for a chat agent to start responding after a minute of wait time.
- **Long prompts alter the p95 even at normal load:** Before the keynote the overall p95 TTFT was 4.7 s, skewed by the time it took for long prompts to be read. That's why Phase 2 sets latency targets per prompt size.

## Setup

- **Pool:** 3 replicas of [llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) v1.1.0, each allowing 16 concurrent requests. Latency settings come from the simulator's own reference values for a 7 to 8B model on an L40S-class GPU: 30ms prefill overhead, 0.8ms per prompt token, 30ms per output token, and up to 2x slowdown at full concurrency. They're placeholders until Phase 5.
- **Gateway:** least-outstanding-requests across the base pool, no spillover. The overflow replica exists but gets no traffic in Phase 1.
- **Traffic:** `curves/launch-day.csv`, a 15-minute launch day. 2 requests/s normally, rising to 2.5 before the keynote, peaking at 9 during the keynote and 7 when the embargo lifts. Poisson arrivals, open loop.
- **Request mix:** 60% short (150 to 400 prompt tokens), 30% medium (800 to 2,000), 10% long (3,000 to 6,000), each with 50 to 300 output tokens. 30% tagged high priority (unused until Phase 3). Placeholder until there's real traffic to model.
- **Same traffic every run:** the load generator uses a fixed random seed (1 by default), so every run sends the same sequence of requests: same arrival times, sizes and priorities. That keeps comparisons between policies fair, since only the policy changes between runs. Latencies still vary a little from run to run because the simulators add their own jitter.

## Changes during this phase

- The first full run was sized wrong: the pool was already over capacity before the keynote, which made the spike meaningless. The curve was adjusted to reflect normal traffic being handled comfortably.
- Requests that timed out waiting in a backend queue were first reported as 502. They're now 504 to accurately describe the root cause.
- The load generator took curve time from the wall clock, so runs with the same seed weren't 100% identical. It now uses a tick counter, and two runs produce the same request list.
- After Phase 2 measured X at about 3 requests/s, normal traffic in the curve dropped from 3 to 2 requests/s so it sits below the spill line. The results above are from the re-run with that curve.

The code, scripts and data files behind this phase are in a private repo, and available on request.
