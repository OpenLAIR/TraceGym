# TraceGym

**Failure-Driven Environment Synthesis for Training Terminal Agents**

Dingjie Song · Yutong Dai · Kai Mei · Lichao Sun · Zeyuan Chen · Ran Xu

[Project page](https://bbsngg.github.io/tracegym/) · [Paper (PDF)](https://bbsngg.github.io/tracegym/assets/tracegym-paper.pdf) · [Interactive example](https://bbsngg.github.io/tracegym/#overview) · [Results](https://bbsngg.github.io/tracegym/#results)

TraceGym turns an agent’s mistakes into executable training environments. It recreates the decision that led to a failure in a different task and uses that task’s original verifier to score the agent’s next attempt.

**Code availability** — This repository currently contains the project overview and citation. Training code, datasets, and model weights are not included.

## Learning to verify an answer

An agent writes `HumanEval` to a file, reads it back, and declares success. The verifier expected `MTEB`. Reading the file confirmed what the agent wrote, but left the answer unchecked.

[![TraceGym diagnoses a self-check, recreates the decision in another task, and trains the agent using the original verifier.](docs/tracegym-overview.webp)](https://bbsngg.github.io/tracegym/#overview)

TraceGym adds one file, `output_review.md`, to a separate task. The note suggests checking that the output exists and parses. The agent must still decide whether to check its contents against the target. The task instructions and verifier stay unchanged.

[Explore how TraceGym selects tasks and validates each environment](https://bbsngg.github.io/tracegym/#method)

## Terminal-Bench 2.1

TraceGym used 120 failed attempts from Qwen3.6-27B to build 225 training environments from a separate task pool. Both models practiced on environments derived from the 27B model’s failures.

| Base model | Base success | TraceGym success | Gain | Attempts per task |
| --- | ---: | ---: | ---: | ---: |
| Qwen3.6-27B | 48.8% | **56.2%** | +7.4 pp | 5 |
| Qwen3.5-4B | 17.2% | **20.2%** | +3.0 pp | 3 |

The 41 benchmark tasks that supplied failure evidence account for most of the 27B gain. Training excluded the benchmark tasks themselves. Differences between TraceGym-27B and the training controls were within trial-to-trial variation. See the [benchmark overlap analysis](https://bbsngg.github.io/tracegym/#overlap) and [controls](https://bbsngg.github.io/tracegym/#controls).

## Citation

```bibtex
@misc{song2026tracegym,
  title        = {TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents},
  author       = {Song, Dingjie and Dai, Yutong and Mei, Kai and Sun, Lichao and Chen, Zeyuan and Xu, Ran},
  year         = {2026},
  howpublished = {\url{https://bbsngg.github.io/tracegym/}}
}
```
