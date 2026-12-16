<p align="center">
  <a href="https://bbsngg.github.io/tracegym/"><img src="docs/tracegym-header.svg" width="100%" alt="TraceGym"></a>
</p>

<p align="center">
  <strong>Failure-Driven Environment Synthesis for Training Terminal Agents</strong>
</p>

<p align="center">
  <a href="https://bbsngg.github.io/"><img src="docs/tags/dingjie-song.svg" alt="Dingjie Song" height="30"></a>
  <a href="https://roth.rbind.io/"><img src="docs/tags/yutong-dai.svg" alt="Yutong Dai" height="30"></a>
  <a href="https://dongyuanjushi.github.io/"><img src="docs/tags/kai-mei.svg" alt="Kai Mei" height="30"></a>
  <a href="https://lichao-sun.github.io/"><img src="docs/tags/lichao-sun.svg" alt="Lichao Sun" height="30"></a>
  <a href="https://www.salesforce.com/blog/author/zeyuan-chen/"><img src="docs/tags/zeyuan-chen.svg" alt="Zeyuan Chen" height="30"></a>
  <a href="https://www.salesforce.com/blog/author/ran-xu/"><img src="docs/tags/ran-xu.svg" alt="Ran Xu" height="30"></a>
</p>

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/"><img src="docs/tags/site.svg" alt="Project page" height="38"></a>
  <a href="https://arxiv.org/abs/2612.23755"><img src="docs/tags/arxiv.svg" alt="arXiv" height="38"></a>
  <a href="https://www.alphaxiv.org/abs/2612.23755"><img src="docs/tags/alpha.svg" alt="alphaXiv" height="38"></a>
  <a href="https://arxiv.org/pdf/2612.23755"><img src="docs/tags/pdf.svg" alt="PDF" height="38"></a>
</p>

<p align="center"><strong>Code coming soon</strong></p>

**TraceGym turns agent failures into training environments.** It recreates the decision that led to a failure in a different task. That task’s original verifier scores each attempt.

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/#overview"><img src="docs/tracegym-demo.svg" width="100%" alt="Task A fails because the agent reads back its own output. TraceGym recreates that choice in Task B and uses the original verifier for training."></a>
</p>

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/#overview"><img src="docs/tags/demo.svg" alt="Demo" height="34"></a>
  <a href="https://bbsngg.github.io/tracegym/#method"><img src="docs/tags/method.svg" alt="Method" height="34"></a>
  <a href="https://bbsngg.github.io/tracegym/#results"><img src="docs/tags/results.svg" alt="Results" height="34"></a>
</p>

<details>
<summary><strong>Why did the agent fail?</strong></summary>

An agent writes `HumanEval` to a file, reads it back, and declares success. The verifier expected `MTEB`. The agent confirmed what it wrote without checking whether the answer was right.

TraceGym adds one file, `output_review.md`, to a different task. The note suggests checking that the output exists and parses. The agent has to decide whether to compare the contents with the target. The instructions and verifier stay unchanged.

<p align="center">
  <a href="docs/tracegym-overview.webp"><img src="docs/tags/figure.svg" alt="View all four steps" height="34"></a>
</p>

</details>

## Terminal-Bench 2.1

TraceGym used **120 failed attempts** by Qwen3.6-27B to build **225 training environments** from a separate task pool. Both models practiced on environments derived from the 27B model’s failures.

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/#main-result"><img src="docs/tracegym-results.svg" width="100%" alt="Success rates. Qwen3.6-27B improves from 48.8% to 56.2%, up 7.4 percentage points. Qwen3.5-4B improves from 17.2% to 20.2%, up 3.0 points."></a>
</p>

The 41 benchmark tasks that supplied failure evidence account for most of the 27B gain. Training excluded the benchmark tasks themselves. Differences between TraceGym-27B and the training controls were within trial-to-trial variation.

<p align="center">
  <a href="https://bbsngg.github.io/tracegym/#overlap"><img src="docs/tags/overlap.svg" alt="Task overlap" height="34"></a>
  <a href="https://bbsngg.github.io/tracegym/#controls"><img src="docs/tags/controls.svg" alt="Training controls" height="34"></a>
</p>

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
@misc{song2026tracegymfailuredrivenenvironmentsynthesis,
  title = {TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents},
  author = {Dingjie Song and Yutong Dai and Kai Mei and Lichao Sun and Zeyuan Chen and Ran Xu},
  year = {2026},
  eprint = {2612.23755},
  archivePrefix = {arXiv},
  primaryClass = {cs.AI},
  url = {https://arxiv.org/abs/2612.23755},
}
```
