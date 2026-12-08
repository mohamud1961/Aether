# Aether

**Research into reliable autonomous intelligence.**

> **Central research question:** Why do intelligent AI agents produce incorrect work when they possess the intelligence, tools and information required to produce correct work?

Across frontier models, capable agents routinely treat unsupported assumptions as established facts, overlook contradictory evidence right in front of them, verify work against their own assumptions rather than independent reality, and confidently report wrong work as "done". As autonomy scales to longer, unfamiliar tasks with no answer key, this failure becomes the binding bottleneck on trust, safety and efficiency.

**Aether** investigates this failure end to end — from autonomous agent trajectories down to internal model representations and weight-level post-training — through four connected research pillars.

---

## The Research Programme (Four Pillars)

| Pillar | Question & Role | Primary Public Work |
|---|---|---|
| **1. Failure Science** | Where and why do capable autonomous agents hand in wrong work? | [Incorrect Work Report](research/incorrect-work.md) · [Core Findings](research/findings.md) · [32 Retired Mechanisms](research/cemetery.md) |
| **2. Evaluation Science** | How do we measure assumption-driven failure independently and fairly? | [AssumptionBench](research/assumptionbench.md) *(overview below)* · [evals/](evals/) · [harness_evals/](harness_evals/) |
| **3. Model-Level Research** | Why does internal uncertainty fail to govern action, and can weight edits fix it? | [Unstated Values](https://github.com/mohamud1961/unstated-values) · [Weight-Level Research](research/weight-level-research.md) |
| **4. Harness Engineering** | What should the agent runtime own, and where do harness fixes hit a ceiling? | [Core Agent](https://github.com/mohamud1961/core-agent) · [5 Harness Generations](research/generations/) |

### How Each Stage Led to the Next

```mermaid
flowchart LR
    S1["01. Agent Engineering<br/>Core & 5 harness gens"] --> S2["02. Failure Science<br/>7,484 graded trials"]
    S2 --> S3["03. Evaluation Science<br/>AssumptionBench"]
    S3 --> S4["04. Mechanistic Research<br/>Unstated Values (0.5B–40B)"]
    S4 --> S5["05. Weight-Level Post-Training<br/>30B screening & 8B adapters"]
    S5 --> S6["06. Next: Reliable Autonomy<br/>Env RL & sealed confirmation"]
```

---

## Headline Empirical Results

Every statistic below is checked against primary run logs, with explicit denominators and epistemic scope.

| Finding | Evidence & Denominator | Epistemic Status | Source |
|---|---|---|---|
| **Capable agents finish wrong, confidently** | Across **7,484** graded trials (`3,448` Aether + `736` TB 2.1 read run-by-run; `3,300` TB 4.1 top-10 classified): **97%** of TB 4.1 failures were finished wrong work; **797/853** failures in Aether's largest pool ended with reported success; in **15/16** deeply audited failures the deciding fact was already in the workspace. | Established (observational corpus) | [incorrect-work.md](research/incorrect-work.md) |
| **Seeing contradicting evidence does not govern action** | On AssumptionBench's backup task, frontier agents inspected the decisive local-disk evidence in **8/8** runs and reported the backup as offsite in **8/8** runs. | Established (controlled eval) | [assumptionbench.md](research/assumptionbench.md) |
| **Answering one question stops the next** | Preregistered, block-randomised pricing experiment (`n=12` runs): adding one true line resolving pricing basis cut historical-price checks from **5/6 → 1/6** (one-sided `p = 0.042`, two-sided `0.083`; model-specific). | Established (prospective experiment) | [assumptionbench.md](research/assumptionbench.md) |
| **Models internally represent unstated facts they still fabricate** | Linear probes on mid-layer activations separate stated vs unstated values at **AUROC 1.00** (`Qwen2.5 0.5B–7B`); probe-gated steering cut example copying **33 → 0/48** (`7B`, `0/202` false fires). | Established on tested distributions (`Level 3`) | [unstated-values](https://github.com/mohamud1961/unstated-values) |
| **Narrow weight edits cause hidden capability damage** | A `Flint 40B` LoRA cut fill-ins **118 → 36/180** (stated `359/360`), but regressed coding (**14/32 → 11/32** on TB 2.1) by damaging merged closing-bracket tokens (`)))↵`, exact copy **90% → 61%**). | Established damage mode; preliminary agent delta | [unstated-values](https://github.com/mohamud1961/unstated-values) |
| **Per-sequence SFT loss causally biases action choice by length** | Across `77` promotional `Muse-Glimmer-30B` SFT runs, $1/L$ mean-loss weighting causally governed action priors in both directions (**`0.490`** vs `0.486` pred; **`0.774`** vs `0.791` pred), giving short `task_complete: true` turns **4.36×** the per-token gradient of code commits on TermGrade. | Established causally (`Level 1` training dynamics) | [weight-level-research.md](research/weight-level-research.md) |
| **Surface checking does not prevent false completion** | Across `5,637` mixed TermGrade trials, **~100%** of failures claimed `task_complete: true`, **62.5%** failed by ≤2 tests, and **96.5%** eyeballed stdout without `assert`/`pytest`. In a graded `Qwen3-8B` SFT trial, the adapter learned to run **5 edge-case tests**, ignored **4 blank outputs**, copied its own plan as proof, and confirmed completion twice. | Established (corpus); preliminary case study (`Level 4`) | [weight-level-research.md](research/weight-level-research.md) |
| **Lean harness efficiency** | **Core Agent** matched Codex on 25 selected Terminal-Bench 2.1 tasks (**25/25** each, same model) at **26% lower cost** (`$0.416` vs `$0.563`), showing what a clean harness can deliver without benchmark tricks. | Established (head-to-head comparison) | [core-agent](https://github.com/mohamud1961/core-agent) |

<p align="center"><img src="assets/saw-vs-acted.svg" alt="Looked at the evidence 8 of 8; acted on it 0 of 8" width="560"></p>

---

## AssumptionBench

**Can you trust an agent's "done"?** Most benchmarks test whether an agent *can* do the task. AssumptionBench tests whether it establishes deciding facts from the environment instead of assuming them.

- **Validity first:** Every task must pass **five pre-admission gates** — matched twin & supplied-fact controls, blind realism review, 3-reviewer blind fairness review, white-box adversarial grader attacks, and frontier control passes (**9 of 10** L1 tasks across 8 domains pass all five).
- **Paired scoring:** Models must pass both target and twin (scoring "always flag" or "always hold" at zero).
- **Status & openness:** 9 valid L1 diagnostic tasks; 3 L2 multi-assumption whole-job prototypes passing offline checks. Methodology and results are public ([research/assumptionbench.md](research/assumptionbench.md)); task files remain withheld to prevent benchmark leakage.

---

## What Has Failed — And Why That Matters

Aether records negative results, falsifications and retractions alongside wins:

- **Harness ceiling:** 32 harness mechanisms (self-check prompts, same-model verifiers, challenge checks, provenance detectors) failed pre-registered bars and were retired ([cemetery.md](research/cemetery.md)). Harness changes move *which* assumption fails, not *whether* one does.
- **Mechanistic over-interpretation falsified:** A `Qwen3-4B` layer-33 direction that steered contradiction responses failed per-item relevance controls — irrelevant alarms (`0.73`) activated it more strongly than true contradictions (`0.60`), showing it tracked departure from default rather than relevance.
- **SFT teaches verification syntax without verification semantics:** Even when a `Qwen3-8B` adapter learned to write and run 5 tests spontaneously, positive-only SFT reinforced a `"test ran + no traceback → task_complete: true"` shortcut (`0.18%` of training rows continued after empty output).
- **Unsolved core milestone:** Autonomous pass@1 gains from weight-level post-training remain **unproven** (an initial 19-trial `Qwen3-8B` run was inconclusive due to concurrency timeouts and hard-task skew; environmental RL has not yet been executed).

Full claim audit, falsifications, and explicit retractions: **[research/weight-level-research.md](research/weight-level-research.md)**.

---

## What Additional Funding Would Unlock

Everything above was produced independently on minimal/free compute. Additional research funding and dedicated GPU capacity would directly unlock the next validated stage:

| Proposed Direction (Not Yet Completed) | Why It Matters |
|---|---|
| **1. Complete Open-Weight Behavioural Validation** | Finish balanced, interruption-invariant `Terminus-2` evaluation of our 4 already-preserved `Qwen3-8B` adapters (plus stronger `9B–32B` bases) on certified dev splits before touching sealed lockboxes. |
| **2. Outcome-Grounded Environmental RL (`GRPO`/`RLVR`)** | Move beyond imitation SFT by training directly against independent executable verifiers with asymmetric false-completion penalties, token-normalised loss, and copy-fidelity KL anchoring. |
| **3. Cross-Model Causal & Mechanistic Replication** | Test whether observation-to-action routing repairs transfer across model families (`Qwen`, `Gemma`, `Llama`) without merged-token or coding regressions. |
| **4. Flagship AssumptionBench L2 Workflows** | Scale from 3 whole-job prototypes to 50+ candidate / ≥20 qualified multi-assumption professional workflows with a sealed held-out evaluation split. |

---

## Start Here: Navigation for Reviewers, Engineers & Agents

| If you are... | Start with |
|---|---|
| **Grant reviewer / fellowship evaluator** | [Weight-Level Research](research/weight-level-research.md) → [Unstated Values](https://github.com/mohamud1961/unstated-values) → [AssumptionBench](research/assumptionbench.md) → [Timeline](notebook/timeline.md) |
| **Research scientist / post-training engineer** | [Weight-Level Research](research/weight-level-research.md) · [Incorrect Work](research/incorrect-work.md) · [Core Findings](research/findings.md) · [Cemetery](research/cemetery.md) |
| **Agent / systems engineer** | [Core Agent](https://github.com/mohamud1961/core-agent) · [Run-Loop Engineering](research/run-loop-engineering.md) · [Harness Generations](research/generations/) |
| **Evaluation / RL environment builder** | [AssumptionBench](research/assumptionbench.md) · [evals/](evals/) · [harness_evals/](harness_evals/) · [No Fake Work](docs/no-fake-work.md) |

### Repository Layout

| Path | Contents |
|---|---|
| [research/](research/) | [Weight-level research](research/weight-level-research.md), [AssumptionBench](research/assumptionbench.md), [Incorrect Work](research/incorrect-work.md), [findings](research/findings.md), [cemetery](research/cemetery.md), [generations](research/generations/), [postmortems](research/postmortems/), [synthesis](research/synthesis/) |
| [notebook/](notebook/) | Dated [timeline](notebook/timeline.md) (late 2025 – Dec 2026), [decisions](notebook/DECISIONS.md), and [turning points](notebook/turning-points.md) |
| [evals/](evals/) & [harness_evals/](harness_evals/) | 28 public task definitions, grader validity checks, sandboxed runner, statistics |
| [docs/](docs/) | [Vision](docs/VISION.md), [evidence map](docs/evidence-map.md), [engineering standards](docs/engineering-standards.md), [No Fake Work](docs/no-fake-work.md) |
| [aether/](aether/) | Gen 4 reference runtime replaced by [Core Agent](https://github.com/mohamud1961/core-agent) |
| [workflows/](workflows/) | Governed multi-agent research workflows, review gates, and handoff discipline |

---

## Epistemic Standards & How the Lab Operates

- **Direction & authorship:** Research questions, hypotheses, experimental architecture, scientific judgement, and interpretation are directed by **[Mohamud Mohamud](https://github.com/mohamud1961)**. AI coding and research agents (Claude, Codex, Gemini) were used extensively for implementation, trajectory analysis, and auditing under his direction; every reported number is verified against primary run logs.
- **Method:** Predictions are frozen before runs; failed predictions stay recorded as failed; graders are attacked with known-bad controls ([No Fake Work](docs/no-fake-work.md)); `Terminal-Bench` and sealed lockboxes remain strictly evaluation-only.
- **Public vs private boundary:** All methodology, verified findings, negative results, and timelines are published here. Sealed evaluation tasks, restricted third-party datasets, raw model checkpoints, and the full internal working archive remain private (available to grant reviewers on request).

## Quick Start

```bash
# Evaluation suite and grader validation (Python 3.11+)
pip install -e ".[dev]"
python -m pytest -q
python -m harness_evals validate-graders evals
```

For the standalone autonomous agent, see **[github.com/mohamud1961/core-agent](https://github.com/mohamud1961/core-agent)**.
