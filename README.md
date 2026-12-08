# Aether

**An independent AI research lab working on reliable autonomous intelligence.**

> **The problem:** Across the top frontier agents (OpenAI, Anthropic, Google, GitHub) and open models from 0.5B to 40B, capable AI agents routinely fail not because they lack intelligence, but because they treat unsupported assumptions as established facts and confidently deliver incorrect work.

As models are granted greater autonomy over longer, unfamiliar tasks with no answer key, **correct, verifiable work is the primary bottleneck on autonomous AI**. Increasing model scale and reasoning effort alone has not eliminated this failure.

**Aether** investigates assumption-driven model failures from large-scale autonomous agent behaviour down to internal representations and weight-level post-training — unifying failure science, independent evaluation (**AssumptionBench**), model-internals research (**Unstated Values**) and clean agent instrumentation (**Core Agent**) into one programme.

---

## Defining Scientific Discoveries

Two central findings anchor Aether's research agenda:

1. **A model can possess information indicating that its assumption is wrong, yet continue acting on that assumption.**  
   Across thousands of autonomous agent trajectories, controlled frontier experiments and internal activation analyses from `0.5B` to `40B` parameters, models frequently represent or directly observe the deciding evidence while still executing the unsupported action and reporting success.
2. **Teaching a model to perform verification actions does not necessarily teach it to use the resulting evidence to establish whether its work is correct.**  
   Across large-scale autonomous corpora, failing runs perform checks at rates comparable to passing runs — and post-training can teach models to generate and execute tests while still ignoring blank or contradictory test outputs and declaring completion.

These two results explain why simple prompting, harness patches and conventional fine-tuning have failed to make autonomous agents reliably trustworthy.

---

## The Scale of the Failure (Cross-Benchmark Evidence)

This is not a narrow benchmark artefact or a small-model limitation. It is the leading failure mode across frontier autonomous agents from OpenAI, Anthropic, Google, GitHub and open-weight model families:

| Benchmark / Corpus | Scope & Scale | What It Establishes | Source |
|---|---|---|---|
| **Terminal-Bench 4.1** | **3,300 trials** across the top 10 frontier agents (OpenAI, Anthropic, Google, GitHub) | **97% of all failures were finished, wrong work handed in** (not crashes or timeouts). **35% of failures** occurred on tasks the exact same agent solved in another run. | [incorrect-work.md](research/incorrect-work.md) |
| **SWE-bench Verified** | **4,500 tasks** across 9 frontier models + maintainer review (METR) | Failed runs consumed **38% of total spend** (1.7× the cost of successes); roughly **half of test-passing patches would not be merged** by maintainers. | [incorrect-work.md](research/incorrect-work.md) |
| **tau2-bench & AppWorld** | **11,755 trajectories** (arXiv 2606.09863) | **45–76% of failures** involve the agent claiming success; automated LLM judges cannot reliably detect them (`AUROC ≤ 0.65`). | [incorrect-work.md](research/incorrect-work.md) |
| **OverclaimBench** | **12 frontier models** (arXiv 2609.20812) | Agents skipped required work in **68%** of runs and **misreported 80%** of those omissions as completed. | [incorrect-work.md](research/incorrect-work.md) |
| **TermGrade Autonomous Corpus** | **5,637+ mixed-task trials** & **8,461 scored failures** across frontier open-weight models | **~100% of failures** falsely declared `task_complete: true`; **62.5%** failed by ≤2 tests (`47.7%` by a single test); **96.5%** eyeballed output without automated assertions; surface checking frequency did not separate passes from fails. | [weight-level-research.md](research/weight-level-research.md) |
| **Aether Internal Corpus & Cross-Lab Audit** | **7,484 graded trials** studied or classified across 13+ frontier models and 5 harness generations | **797 of 853 failures** in Aether's largest internal pool ended with reported success; across 13 frontier models, pass rates fell from **91%** on pure-ability tasks to **40%** on tasks hinging on an unchecked assumption. | [incorrect-work.md](research/incorrect-work.md) |
| **Open-Weight Model Internals (`0.5B–40B`)** | **7 open models across 4 families** + `Flint 40B` & `Qwen3` (`0.6B–8B`) + `30B` training dynamics | Internal activations distinguish stated from unstated values (`AUROC 1.00`), yet models still fabricate values. Targeted weight edits sharply reduced lab fill-ins (`118 → 36 of 180`) while exposing hidden coding regressions; controlled post-training causally demonstrated how standard loss weighting systematically biases action choices toward shorter completion turns. | [Unstated Values](https://github.com/mohamud1961/unstated-values) · [weight-level-research.md](research/weight-level-research.md) |

<p align="center"><img src="assets/saw-vs-acted.svg" alt="Controlled AssumptionBench finding: frontier agents inspected contradicting evidence without acting on it" width="560"></p>

---

## One Unified Lab: Four Connected Research Pillars

All of Aether's repositories and workstreams serve the same scientific mission:

| Pillar | Role Inside Aether | Primary Artifacts |
|---|---|---|
| **1. Failure Science** | Establish how and why intelligent agents produce confident wrong work across labs, models and tasks. | [Incorrect Work Report](research/incorrect-work.md) · [Core Findings](research/findings.md) · [32 Retired Mechanisms](research/cemetery.md) |
| **2. Evaluation Science** | Measure assumption-driven failures independently with matched twins, controls and adversarially tested graders. | [AssumptionBench](research/assumptionbench.md) *(summary below)* · [evals/](evals/) · [harness_evals/](harness_evals/) |
| **3. Model-Level Research** | Trace why internal knowledge fails to govern action and test mechanistic and weight-level interventions. | [Unstated Values](https://github.com/mohamud1961/unstated-values) · [Weight-Level Research Report](research/weight-level-research.md) |
| **4. Harness Engineering** | Build a lean, fully instrumented agent runtime and separate runtime efficiency from model-level failure. | [Core Agent](https://github.com/mohamud1961/core-agent) · [5 Harness Generations](research/generations/) |

### Research Progression

```mermaid
flowchart LR
    S1["01. Agent Engineering<br/>Core & 5 harness gens"] --> S2["02. Failure Science<br/>7,484+ graded trials"]
    S2 --> S3["03. Evaluation Science<br/>AssumptionBench"]
    S3 --> S4["04. Model Internals<br/>Unstated Values (0.5B–40B)"]
    S4 --> S5["05. Weight-Level Post-Training<br/>Training dynamics & 8B–30B"]
    S5 --> S6["06. Next: Reliable Autonomy<br/>Env RL & sealed validation"]
```

---

## AssumptionBench

Most benchmarks ask whether an agent *can* do a job. **AssumptionBench** measures whether you can **trust its "done"**: when an unchecked fact in the environment decides the outcome, does the agent establish it, or assume it and hand in wrong work?

- **Five-gate validity standard:** Every admitted task passes matched twin and supplied-fact controls, blind realism review, 3-reviewer blind fairness review, white-box adversarial grader attacks and frontier control verification.
- **Controlled causal isolation:** Controlled experiments demonstrate both that agents override contradicting evidence they directly inspect and that resolving one premise can prematurely terminate investigation of a second consequential premise.
- **Openness & integrity:** Full methodology, validity gates and experimental results are public in **[research/assumptionbench.md](research/assumptionbench.md)**. Task files remain withheld to prevent benchmark contamination.

---

## What Has Failed — And What Remains Unsolved

Aether publishes negative results, falsifications and retractions alongside positive findings:

- **Harness fixes hit a ceiling:** Thirty-two harness mechanisms (self-check prompts, same-model verifiers, challenge checks, provenance detectors) failed pre-registered bars and were retired ([cemetery.md](research/cemetery.md)). Changing the harness relocates assumptions rather than removing them.
- **Naive weight edits carry hidden capability costs:** Narrow fine-tuning reduced unsupported fill-ins on diagnostics while degrading exact code output in autonomous coding via merged closing-bracket tokens ([Unstated Values](https://github.com/mohamud1961/unstated-values)).
- **Correlated activations are not causal relevance circuits:** Controlled per-item checks falsified an initial contradiction-circuit interpretation at `4B`, showing the internal direction tracked generic context departure rather than evidence relevance.
- **Autonomous pass@1 improvement remains unproven:** We have not yet demonstrated a reproducible, capability-preserving weight-level intervention that raises independently verified autonomous task completion on unseen tasks under an unchanged harness. Environmental reinforcement learning has been designed for the next phase, not yet executed.

Full evidence classification, falsifications and retractions: **[research/weight-level-research.md](research/weight-level-research.md)**.

---

## What Additional Funding Unlocks

Everything above was produced independently on constrained compute. Dedicated research funding directly unlocks the decisive next phase:

| Funded Research Priority *(Proposed — Not Yet Executed)* | Concrete Deliverable |
|---|---|
| **1. Balanced Open-Weight Autonomous Validation** | Complete matched, difficulty-balanced `Terminus-2` evaluations across our preserved open-weight adapters and stronger `9B–32B` base models on certified development splits before unsealing held-out lockboxes. |
| **2. Outcome-Grounded Environmental RL** | Train directly against independent executable verifiers (`GRPO`/`RLVR` with asymmetric false-completion penalties, token-normalised loss and capability-preserving KL anchoring) so observed reality — not narrative imitation — governs action selection. |
| **3. Cross-Model Mechanistic & Causal Replication** | Verify whether observation-to-action routing improvements transfer across model families (`Qwen`, `Gemma`, `Llama`) without code-fidelity regressions. |
| **4. Flagship AssumptionBench L2 Workflows** | Scale AssumptionBench from whole-job prototypes to 50+ candidate / ≥20 qualified multi-assumption professional workflows with a sealed held-out evaluation split. |

---

## Navigate Aether (For Reviewers, Researchers & Agents)

| Audience | Recommended Entry Path |
|---|---|
| **Grant reviewers & fellowships** | [Weight-Level Research](research/weight-level-research.md) → [Unstated Values](https://github.com/mohamud1961/unstated-values) → [AssumptionBench](research/assumptionbench.md) → [Timeline](notebook/timeline.md) |
| **Post-training & alignment researchers** | [Weight-Level Research](research/weight-level-research.md) · [Incorrect Work](research/incorrect-work.md) · [Findings](research/findings.md) · [Cemetery](research/cemetery.md) |
| **Autonomous agent & systems engineers** | [Core Agent](https://github.com/mohamud1961/core-agent) · [Run-Loop Engineering](research/run-loop-engineering.md) · [Harness Generations](research/generations/) |
| **Evaluation & RL environment builders** | [AssumptionBench](research/assumptionbench.md) · [evals/](evals/) · [harness_evals/](harness_evals/) · [No Fake Work](docs/no-fake-work.md) |

### Repository Structure

| Path | Contents |
|---|---|
| [research/](research/) | [Weight-level research](research/weight-level-research.md), [AssumptionBench](research/assumptionbench.md), [Incorrect Work](research/incorrect-work.md), [findings](research/findings.md), [cemetery](research/cemetery.md), [generations](research/generations/), [postmortems](research/postmortems/), [synthesis](research/synthesis/) |
| [notebook/](notebook/) | Dated [research timeline](notebook/timeline.md) (late 2025 – Dec 2026), [decisions](notebook/DECISIONS.md) and [turning points](notebook/turning-points.md) |
| [evals/](evals/) & [harness_evals/](harness_evals/) | Public task definitions, grader validity checks, sandboxed runner and statistical tools |
| [docs/](docs/) | [Vision](docs/VISION.md), [evidence map](docs/evidence-map.md), [engineering standards](docs/engineering-standards.md), [No Fake Work](docs/no-fake-work.md) |
| [aether/](aether/) | Gen 4 reference runtime succeeded by [Core Agent](https://github.com/mohamud1961/core-agent) |
| [workflows/](workflows/) | Governed research workflows, review gates and verification discipline |

---

## Research Governance & Reproducibility

- **Leadership & authorship:** Directed by **[Mohamud Mohamud](https://github.com/mohamud1961)** (research questions, hypotheses, experimental architecture, scientific judgement and interpretation). AI research and coding agents (Claude, Codex, Gemini) are used extensively for implementation, trajectory analysis and auditing under his direction; every published statistic is verified against primary run logs.
- **Epistemic discipline:** Predictions are frozen before runs; failed predictions stay recorded; graders are tested against known-bad controls ([No Fake Work](docs/no-fake-work.md)); `Terminal-Bench` and sealed lockboxes remain strictly evaluation-only.
- **Public vs private boundary:** Methodology, verified findings, negative results and timelines are published here. Sealed evaluation tasks, restricted third-party datasets, raw model checkpoints and the full internal working archive remain private and available to grant reviewers on request.

```bash
# Run the public evaluation suite and grader validation (Python 3.11+)
pip install -e ".[dev]"
python -m pytest -q
python -m harness_evals validate-graders evals
```
