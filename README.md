# LLM traffic gateway

This service manages LLM traffic on hybrid infrastructure, prioritizing owned hardware and utilizing cloud capacity during traffic spikes to handle the overflow. Tested against simulated and real GPU traffic. 

On a simulated traffic pattern emulating a product launch-day spike, this configuration kept 99.4% to 99.8% of requests on performance targets over three runs, against 23% to 30% for owned GPUs alone, and 85% for reactive autoscaling. To get there, it sent 16% to 21% of requests to a smaller model. The pools are simulated, and the simulator was calibrated against measurements from a real GPU.

![This design against owned GPUs only, a cold cloud pool and a warm one without the degrade step, on the same launch-day spike](results/phase-5-final-launch.png)

## What you're looking at

This is a portfolio project. It models a company's public facing chat agent on the day of a major product launch and keynote, with short ramp up, sharp spikes at the keynote and embargo lift, and a long tail after.

This repo is the write-up: this page, the design, and one document per phase with its charts. 
The code and the raw result files are in a private repo, available on request.

![Simulator layout: load generator, gateway, base, overflow and small-model pools, Prometheus and Grafana, all in Docker Compose](docs/diagrams/docker-schema-2.png)


| Technology                                                          | Usage                                                                   |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Go                                                                  | The gateway (an OpenAI-compatible streaming proxy) and a load generator |
| [llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) | Stands in for GPU servers running vLLM, with realistic latency settings |
| Docker Compose                                                      | Runs the whole setup on one laptop                                      |
| Prometheus and Grafana                                              | Metrics, dashboards and alert rules                                     |
| Python and matplotlib                                               | Analysis, comparison tables and charts                                  |
| Envoy (modeled)                                                     | Its documented defaults are the health-based failover baseline          |
| vLLM on RunPod                                                      | The real-GPU runs in Phase 5                                            |
| Llama 3.1 8B Instruct (Meta)                                        | The real model in Phase 5, downloaded from Hugging Face                 |
| Llama 3.2 3B Instruct (Meta)                                        | The smaller model for the degrade step in Phase 5                       |

The code in this project is just a tool, the end goal. My objective is to show one way of solving a problem: take a real infrastructure challenge, pick tools that fit it, test the idea against the usual alternatives, and keep iterating to find and document the design's strengths and flaws. It's done when I can say the concept has value, or that the hypothesis falls short and there are better options to pursue, and the notes will show honestly what worked and what didn't. 

## The challenge

Let's say we are a company that has an LLM-backed chat assistant. We have sufficient on-prem capacity to serve models on our own GPUs for this agent, and it works great for usual daily traffic. For occasional overflow and disaster recovery, we have a cloud account. However, we want to optimize the use of our existing capacity instead of unnecessarily paying extra to run the requests in the cloud. Most of the time, the GPUs hold up beautifully, but events can pop up that push the infra beyond what it is designed to handle. 

Consider a keynote on product launch day, which sends a huge surge of traffic towards this chat agent, and at various points the traffic ebbs and flows in varying degrees (e.g. press embargo lifting). People are interested, and have back and forth conversations with this agent as the day progresses, increasing their prompt length per session as they go. For the purpose of this project, this is modeled, not measured. 

Usual answers:
- **Increase on-prem GPU to handle all the traffic:** even if you got your hands on the GPUs, you'd have idle capacity sitting around doing nothing outside these occasional traffic surges. 
- **Pre-scale cloud capacity on a schedule:** someone needs to be responsible for the windows, and figure out when to step in and tweak the start/end times. This is workable for scheduled events, but won't cover us for unplanned traffic spikes. 
- **Autoscale cloud capacity:** a new GPU has to load the model first, so the cloud assist won't arrive on time. 
- **Count on the load balancer's backup pool:** failovers are built for outages, not load. Our servers will be busy, not unhealthy, so traffic never moves. 

This isn't an imaginary scenario. Superhuman (Grammarly) has written about running its own vLLM servers alongside a managed provider and shifting traffic between them, and Databricks calls over provisioning for spiky demand "extremely expensive and impractical." Links are in [Sources](#sources).
## One way to solve it

Monitor the utilization on the GPUs, and only send overflow to the cloud. Additionally, keep a small but sufficient amount of traffic going to the cloud to keep the model warm enough to be able to handle some of that overflow traffic as it scales in parallel.
### The Design

1. **Find out what the owned GPUs can really sustain.** Not their maximum capacity, but what they can comfortably manage without latency creeping up. This is X. The spill line sits at a % of X, which leaves some headroom for the cloud pool to scale up, but not so low that we pay for cloud capacity we didn't need. 
2. **Keep a small cloud pool warm.** It gets a trickle of real traffic, all the time, so it's ready when needed, and if it breaks you find out before the spike, not during it.
3. **Spill the excess, don't split the traffic.** When traffic crosses the line, new requests above it go to the cloud pool, and that pool scales up.
4. **Degrade before failing.** If both pools are full, low-priority requests get a smaller model or a shorter answer. High-priority requests are never degraded.
5. **Shed as a last resort.** Low-priority requests get a 429 with a Retry-After, and alerts fire at each step so that everyone is aware and can make informed decisions.

LLM traffic needed a few changes from how I'd do this for a "regular" API:

- **Requests hitting the same endpoint/path don't cost the same:** one request can cost 100x more than another, so load is measured in tokens per second, not requests per second.
- **Responses stream for a long time:** before turning the spill off, in-flight responses need to finish. 
- **CPU health is not indicative of system health:** GPUs run out of memory before the CPU looks busy, so the gateway must also poll each server's own queue and memory use.

The full design is in [docs/design.md](docs/design.md).

###  Building and Testing

The work is split into phases, and has a defined work product on completion. Each comparison replays the same traffic and seed, so the only variable is the routing policy. 
"On target" is defined as: the request succeeded and the first token arrived within the target time for the prompt size. 

The traffic model is a 15 minute event, with 2 spikes, and the biggest spike is about 3x what the owned GPUs can sustain. 

| Phase                                      | Goal                                                                                  | Result                                                                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [1. Show the problem](docs/phase-1.md)     | Understand how GPUs with no cloud backup behave under load.                           | 24.9% on target. They fell over at both spikes and never recovered.                   |
| [2. Measure capacity](docs/phase-2.md)     | Identify our system's "X" number.                                                     | X ≈ 3,500 tokens/s. Half a step above that, short prompts missed their target by almost 7x. |
| [3. Compare alternatives](docs/phase-3.md) | Test whether the hybrid spillover design has compelling advantages over other options | 99.1% on target, vs 25% for failover and 76% for autoscaling.                         |
| [4. Break things](docs/phase-4.md)         | Find weaknesses in the design model.                                                  | Held up through a long event, a cloud outage and a hung server.                       |
| [5. Real hardware](docs/phase-5.md)        | After proving the theory, calibrate against an actual GPU and validate the outputs.   | Recalibrated on a real L40S, then all comparisons rerun with chat conversations.      |

Phase 3 Baselines:
![Phase 3 comparison](results/phase-3-baselines.png)

The cost of 99.1%: about a quarter of requests were degraded, and 5 out of 3,277 got a 429. Phase 3 used placeholder settings, and Phase 5 below reruns it on measured ones.

**Phase 4 highlights**
- **Long event:** 99.5% on target for 45 minutes at 1.5x capacity, hands off.
- **Provisioning:** 1.06 cloud replica-hours vs 1.75 for running at peak size.
- **Cloud outage:** failures went from 12.9% to 0.7%, and the alert fired 140s before the spike.
- **Hung server:** 92.8% to 96.9% on target with a first-token deadline.

**Phase 5** ran Llama 3.1 8B Instruct on vLLM on one L40S. The real GPU was faster than the placeholder settings, with prompt reading about 9x faster and generation about 30% faster. One GPU holds a 1s time to first token up to between 2.25 and 2.5 requests a second for this traffic. The small model for the degrade step (Llama 3.2 3B Instruct) was measured too. The simulator settings were updated to match these numbers, and the phases were repeated to validate the findings.

### Learnings

Some assumptions had to be adjusted, particularly with the routing and alerting, in order to make the design worth considering:  
- **Over-eager degrade:** Initially, almost 40% of requests were being downgraded despite outstanding cloud capacity. The routing has been adjusted to only degrade requests in excess of total hybrid capacity. 

- **High priority wasn't protected while the cloud scaled:** 80.2% on target, then 99.4% after reserving owned capacity for them.

- **The "backup isn't ready" alert never fired:** it only checked while spill was off, and retries that succeeded on the owned pool hid the failures. It now counts every failed start.

### Caveats

- **A slow but working cloud pool is a weak spot:** 87.9% on target, and worse when clients ignore Retry-After. Nothing fails, so nothing gets ejected, and slow because broken looks the same as slow because busy.

- **Simulated instances:** Multi-replica runs are simulated. Phase 5 calibrated the simulator on one real GPU.

- **Modeled traffic:** There's no actual traffic data source that shows production facing requests and LLM agent responses, so the traffic curves are not true measurements, just inferred. 

- **One GPU:** The first real run was repeated on another host. The second, which set the final capacity and small model numbers, wasn't.

- **A demo, not production:** In order to keep the breadth of the project manageable, many production-grade components are deliberately kept out of scope, including authentication, multi-region availability, Kubernetes/production-ready deployment stacks, and cache-aware routing. 

## What I'd do next

For all items, see [full list](docs/next-steps.md): 
- **Separate lanes:** one spill rule can't, and shouldn't, be used for chat and one-shot calls.
- **Route by data classification:** this changes what can spill at all, and reflects real world traffic shaping.
- **Detect stuck servers by progress:** it closes the gap Phase 4 found.

## The code and the raw results

The gateway, the load generator, the scripts and the per-request result files behind every table are in a private repo. I'm happy to share it, just ask. The phase write-ups mention files like `scripts/compare.py` or `results/phase-5/final/`. Those paths are in that repo, which also has the commands to reproduce each result and how close a rerun should land.

## Models and licenses

Phase 5 ran Meta's Llama 3.1 8B Instruct and Llama 3.2 3B Instruct, downloaded from Hugging Face and served with vLLM. Llama 3.1 is licensed under the [Llama 3.1 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/LICENSE) and Llama 3.2 under the [Llama 3.2 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_2/LICENSE), Copyright © Meta Platforms, Inc. All Rights Reserved.

This repo doesn't include any model weights, tokenizer files or other files from Meta, just my own latency and throughput measurements and charts. This project isn't affiliated with or endorsed by Meta, Hugging Face, RunPod or any of the other projects named here.

## Sources

- [Superhuman (Grammarly), scaling inference to 100B+ requests a week](https://blog.superhuman.com/scaling-gec-inference/)
- [Databricks, Reliable LLM Inference at Scale](https://www.databricks.com/blog/reliable-llm-inference-scale)
- [Envoy outlier detection docs](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/outlier_detection.proto)
- [AWS, fast model loading for inference on EKS](https://aws.amazon.com/blogs/containers/fast-model-loading-for-ai-inference-on-amazon-eks) (basis for the 3-minute cold start)
