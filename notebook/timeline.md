# Timeline, Late 2025 to December 2026

This page records the dated progression of the Aether research programme — from early harness architectures through failure science, AssumptionBench, mechanistic probing (`Unstated Values`) and weight-level post-training. Failed tests, falsified claims and quarantined runs are kept in chronological order so reviewers can trace how each empirical limitation drove the next phase of research.

**Harness generations:** Gen 1 planner memory (late 2025 – Feb 2026), Gen 2 receipt kernel (May – Jul 2026), Gen 3 architect–solver–verifier (Jul – Aug 2026), Gen 4 persistent worker with independent verifier (Aug – Oct 2026), Gen 5 **Core Agent** (Oct – Nov 2026).

## 2025

- **Late 2025:** Gen 1 starts: a planner acts as external memory for a stateless coding agent.

## 2026 — Harness Engineering & Failure Science

- **2026-02-20:** Gen 1 pivots for the third time (earlier pivots 22 Dec 2025 and 11 Jan 2026) and ends 25 Feb after an oracle-mount leak; the oracle-free verifier concept survives.
- **2026-03-30:** Governed multi-agent research model adopted: one principal, bounded specialists, separate research ledger.
- **2026-04-04:** First mechanism map notes that verifier status and final task success are not equivalent.
- **2026-04-06:** Deep synthesis waves study 312 external agent runs across 12+ failure families.
- **2026-05-13:** Eval-first reset: promotion authority moves from design packets to scored evaluations.
- **2026-05 to 07:** Gen 2 (receipt kernel) built; full run (12 Jun) exposes launch validity defects (`216/241` invalid); offline E2E evaluation and 500-line module cap instituted (18 Jun).
- **2026-07-03 to 07-19:** Gen 3 (architect–solver–verifier) promoted, then audited (`NOT READY`, 20 findings); rate-limit storm postmortem (9 Jul) reveals a "78.5%" batch was 456/482 errored verifier rounds.
- **2026-08-05 to 09-08:** Gen 4 (persistent worker + independent verifier) built and qualified (`301/301` local, `301/301` shared Linux, `16/16` Docker). Stable-context dedup retired (`-29%` per call raised total calls `+56%`).
- **2026-10-01 to 10-11:** Pre-held-out audit finds 98.8% non-observed context by turn 16; held-out October board falsifies Gen 4 lift (`5/9` vs stock `4/6`), launching **Gen 5 (Core Agent)** — lean runtime with cache-stable prefix and full call logging.
- **2026-10-12 to 11-18:** **Core Agent** matches Codex head-to-head on Terminal-Bench 2.1 at **26% lower cost** (`$0.416` vs `$0.563`). Failure-science synthesis expands across **7,484 graded trials** (including 3,300 Terminal-Bench 4.1 top-10 trials where 97% of failures were finished wrong work), establishing unsupported assumptions and false completion as the leading autonomous failure mode ([incorrect-work.md](../research/incorrect-work.md)).

## 2026 — Model Internals, AssumptionBench & Weight-Level Post-Training

- **2026-11-20 to 11-26:** **[Unstated Values](https://github.com/mohamud1961/unstated-values)** established across 7 open models (`0.5B–550B`) and `Flint 40B`: mid-layer linear probes separate stated from unstated values at **AUROC 1.00** (`Qwen2.5 0.5B–7B`); probe-gated steering suppresses example copying with zero stated-answer false fires; `Flint 40B` LoRA cuts fill-ins (`118 → 36 of 180`) while exposing merged closing-bracket coding regressions. `Core Agent` and `Unstated Values` published as public Aether repositories.
- **2026-11-28 to 11-30:** **AssumptionBench** establishes five-gate validity across 8 professional domains; controlled frontier experiments show agents overriding contradicting evidence they directly inspect and terminating further checks once a single premise is resolved ([assumptionbench.md](../research/assumptionbench.md)).
- **2026-12-03 to 12-06:** Small-model mechanistic and post-training investigations (`Qwen3-0.6B/1.7B/4B`): `0.6B` SFT memorises seen premise families without unseen transfer; `Qwen3-4B` explicitly judges contradicted premises false when queried directly yet still acts on them inside the agent loop; matched per-item controls falsify an initial layer-33 contradiction-circuit interpretation (`irrelevant alarm 0.73 > contradiction 0.60`); blind trace-only coding fails seed checks because readers cannot spot unmentioned premises.
- **2026-12-07:** Internal audit uncovers and **quarantines** a synthetic-frame `N`-label bug (`75/75` held-out groups). TermGrade corpus audit (`5,637+` mixed trials; `8,461` scored failures) establishes ~100% false completion, `62.5%` near-miss failures (`≤2` tests), and `96.5%` naked stdout eyeballing. Controlled `30B` SFT experiments causally prove in both directions that per-sequence mean loss biases learned action preferences by target length (`0.490` vs `0.486` pred; `0.774` vs `0.791` pred).
- **2026-12-07 to 12-08:** Completed controlled `30B` post-training ablations (replicating gains from same-trial conditional-warrant arcs and automated assertion trajectories at the training-proxy level while falsifying high-surprise SFT, single-teacher SFT and cross-domain warm-starting) and trained **4 preserved open-weight `Qwen/Qwen3-8B` LoRA adapters** while keeping sealed evaluation lockboxes untouched. Initial autonomous evaluation exposed severe infrastructure concurrency confounding (classified inconclusive), while forensic trajectory analysis isolated the programme's core post-training lesson: **teaching verification actions does not automatically teach models to let observed output override prior beliefs** ([weight-level-research.md](../research/weight-level-research.md)).
- **2026-12-08:** Programme consolidated and documented to support independent open-weight behavioural validation, outcome-grounded environmental RL and AssumptionBench L2 workflow scaling.
