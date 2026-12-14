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

<p align="center"><strong>Code coming soon</strong></p>

**TraceGym turns agent failures into training environments.** It recreates the decision that led to a failure in a different task. That task’s original verifier scores each attempt.

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/#overview"><img src="docs/tracegym-demo.svg" width="100%" alt="Task A fails because the agent reads back its own output. TraceGym recreates that choice in Task B and uses the original verifier for training."></a>
</p>

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/#overview"><strong>Try the decision →</strong></a> &nbsp;·&nbsp;
  <a href="https://bbsngg.github.io/tracegym/#method">See method</a>
</p>

<details>
<summary><strong>Why did the agent fail?</strong></summary>

An agent writes `HumanEval` to a file, reads it back, and declares success. The verifier expected `MTEB`. The agent confirmed what it wrote without checking whether the answer was right.

TraceGym adds one file, `output_review.md`, to a different task. The note suggests checking that the output exists and parses. The agent has to decide whether to compare the contents with the target. The instructions and verifier stay unchanged.

[View the four steps side by side](docs/tracegym-overview.webp)

</details>

## Terminal-Bench 2.1

TraceGym used **120 failed attempts** by Qwen3.6-27B to build **225 training environments** from a separate task pool. Both models practiced on environments derived from the 27B model’s failures.

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/#main-result"><img src="docs/tracegym-results.svg" width="100%" alt="Success rates. Qwen3.6-27B improves from 48.8% to 56.2%, up 7.4 percentage points. Qwen3.5-4B improves from 17.2% to 20.2%, up 3.0 points."></a>
</p>

The [41 benchmark tasks that supplied failure evidence](https://bbsngg.github.io/tracegym/#overlap) account for most of the 27B gain. Training excluded the benchmark tasks themselves. Differences between TraceGym-27B and the [training controls](https://bbsngg.github.io/tracegym/#controls) were within trial-to-trial variation.

<details>
<summary><strong>Scores and evaluation protocol</strong></summary>

| Model | Base | TraceGym | Gain |
| :--- | ---: | ---: | ---: |
| Qwen3.6-27B | 48.8% | **56.2%** | +7.4 pp |
| Qwen3.5-4B | 17.2% | **20.2%** | +3.0 pp |

We measured success over five attempts per task for 27B and three for 4B. Each bar spans 0–100%. Blue shows the base success rate and green shows the gain in percentage points (pp).

</details>

## Citation

```bibtex
@misc{song2026tracegym,
  title        = {TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents},
  author       = {Song, Dingjie and Dai, Yutong and Mei, Kai and Sun, Lichao and Chen, Zeyuan and Xu, Ran},
  year         = {2026},
  howpublished = {\url{https://bbsngg.github.io/tracegym/}}
}
```
