<p align="center">
  <a href="https://bbsngg.github.io/tracegym/"><img src="docs/tracegym-header.svg" width="100%" alt="TraceGym"></a>
</p>

<p align="center">
  <strong>Failure-Driven Environment Synthesis for Training Terminal Agents</strong><br>
  Dingjie Song · Yutong Dai · Kai Mei · Lichao Sun · Zeyuan Chen · Ran Xu
</p>

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/"><strong>Project page</strong></a> ·
  <a href="https://bbsngg.github.io/tracegym/assets/tracegym-paper.pdf" title="Read the paper (PDF)">Paper</a> ·
  <a href="https://bbsngg.github.io/tracegym/#overview">Demo</a> ·
  <a href="https://bbsngg.github.io/tracegym/#results">Results</a>
</p>

**TraceGym turns an agent’s mistakes into executable training environments.** It recreates the decision that led to a failure in another task and uses that task’s original verifier to score the retry.

[![An agent mistakes reading its own output for verification. TraceGym recreates the decision in another task and trains the agent with feedback from the verifier.](docs/tracegym-overview.webp)](https://bbsngg.github.io/tracegym/#overview)

## What would you check?

An agent writes `HumanEval` to a file, reads it back, and declares success. The verifier expected `MTEB`. The agent confirmed what it wrote without checking whether the answer was right.

TraceGym adds one file, `output_review.md`, to a different task. The note suggests checking that the output exists and parses. The agent has to decide whether to compare the contents with the target. The instructions and verifier stay unchanged.

[Try the decision yourself →](https://bbsngg.github.io/tracegym/#overview) &nbsp;·&nbsp; [See how tasks are built →](https://bbsngg.github.io/tracegym/#method)

## Terminal-Bench 2.1

TraceGym used **120 failed attempts** by Qwen3.6-27B to build **225 training environments** from a separate task pool. Both models practiced on environments derived from the 27B model’s failures.

| Model | Base | TraceGym | Gain |
| :--- | ---: | ---: | ---: |
| Qwen3.6-27B | 48.8% | **56.2%** | +7.4 pp |
| Qwen3.5-4B | 17.2% | **20.2%** | +3.0 pp |

Success rates cover five attempts per task for 27B and three for 4B. The [41 tasks that supplied failure evidence](https://bbsngg.github.io/tracegym/#overlap) account for most of the 27B gain. Training excluded the benchmark tasks themselves. Differences between TraceGym-27B and the [training controls](https://bbsngg.github.io/tracegym/#controls) were within trial-to-trial variation.

## Code availability

This repository contains the project overview and citation. Training code, datasets, and model weights are not included.

## Citation

```bibtex
@misc{song2026tracegym,
  title        = {TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents},
  author       = {Song, Dingjie and Dai, Yutong and Mei, Kai and Sun, Lichao and Chen, Zeyuan and Xu, Ran},
  year         = {2026},
  howpublished = {\url{https://bbsngg.github.io/tracegym/}}
}
```
