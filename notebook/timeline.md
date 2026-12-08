# Timeline, Late 2025 to December 2026

This page records the dated progression of the Aether research programme — from early harness architectures through failure science, AssumptionBench, mechanistic probing (`Unstated Values`), and weight-level post-training. Failed tests, falsified claims, and quarantined runs are kept in chronological order so reviewers can see how each limitation drove the next scientific phase.

**Harness generations:** Gen 1 planner memory (late 2025 – Feb 2026), Gen 2 receipt kernel (May – Jul 2026), Gen 3 architect–solver–verifier (Jul – Aug 2026), Gen 4 persistent worker with independent verifier (Aug – Oct 2026), Gen 5 **Core Agent** (Oct – Nov 2026).

## 2025

- **Late 2025:** Gen 1 starts: a planner acts as external memory for a stateless coding agent.

## 2026 — Harness Engineering & Failure Science

- **2026-02-20:** Gen 1 pivots for the third time (earlier pivots 22 Dec 2025 and 11 Jan 2026) and ends 25 Feb after an oracle-mount leak; the oracle-free verifier concept survives.
- **2026-03-30:** Governed multi-agent operating model adopted: one principal, bounded specialists, separate research ledger.
- **2026-04-04:** First mechanism map notes that verifier status and final task success are not equivalent.
- **2026-04-06:** Deep synthesis waves study 312 external agent runs across 12+ failure families.
- **2026-05-13:** Eval-first reset: promotion authority moves from design packets to scored evaluations.
- **2026-05 to 07:** Gen 2 (receipt kernel) built; full run (12 Jun) exposes launch validity defects (`216/241` invalid); offline E2E evaluation and 500-line module cap instituted (18 Jun).
- **2026-07-03 to 07-19:** Gen 3 (architect–solver–verifier) promoted, then audited (`NOT READY`, 20 findings); rate-limit storm postmortem (9 Jul) reveals a "78.5%" batch was 456/482 errored verifier rounds.
- **2026-08-05 to 09-08:** Gen 4 (persistent worker + independent verifier) built and qualified (`301/301` local, `301/301` shared Linux, `16/16` Docker). Stable-context dedup retired (`-29%` per call raised total calls `+56%`).
- **2026-10-01 to 10-11:** Pre-held-out audit finds 98.8% non-observed context by turn 16; held-out October board falsifies Gen 4 lift (`5/9` vs stock `4/6`), launching **Gen 5 (Core Agent)** — lean runtime with cache-stable prefix and full call logging.
- **2026-10-12 to 11-18:** **Core Agent** head-to-head on 25 Terminal-Bench 2.1 tasks matches Codex (`25/25` each) at **26% lower cost** (`$0.416` vs `$0.563`). Failure-science audit expands across **7,484 graded trials** (`3,448` Aether + `736` TB 2.1 read run-by-run; `3,300` TB 4.1 classified), establishing that `797/853` failures in Aether's largest pool ended in confident false completion and `15/16` audited failures had the deciding fact already in the environment ([incorrect-work.md](../research/incorrect-work.md)).

## 2026 — Mechanistic Research, AssumptionBench & Weight-Level Post-Training

- **2026-11-20 to 11-26:** **[Unstated Values](https://github.com/mohamud1961/unstated-values)** established across 7 open models (`0.5B–550B`) and `Flint 40B`: mid-layer linear probes achieve **AUROC 1.00** (`Qwen2.5 0.5B–7B`); probe-gated steering cuts copied values `33→0/48` (`7B`, `0/202` false fires); `Flint 40B` LoRA cuts fill-ins `118→36/180` but regresses coding (`14/32→11/32`) by damaging merged closing-bracket tokens (`)))↵`, copy probe `90%→61%`). `Core Agent` and `unstated-values` published as standalone public repositories.
- **2026-11-28 to 11-30:** **AssumptionBench** reaches **9 of 10** valid L1 tasks across 8 domains (all passing 5 validity gates including white-box grader attacks); controlled backup runs show **8/8** saw deciding evidence, **0/8** acted. Preregistered pricing experiment (`30 Nov`) proves resolving one premise cuts checking a second consequential premise from **5/6 → 1/6** (one-sided `p = 0.042`, model-specific).
- **2026-12-03 to 12-06:** Small-model mechanistic & post-training lab (`Qwen3-0.6B/1.7B/4B`): `0.6B` SFT lifts seen checking (`5%→88%`) with `0%` unseen transfer; `Qwen3-4B` judges contradicted premises `FALSE` directly on `4/6` families where it still acted on the old premise; per-item relevance controls **falsify** the layer-33 contradiction-circuit interpretation (`irrelevant alarm 0.73 > contradiction 0.60`); blind trace-only coding fails seed checks (`Clock 0/5`).
- **2026-12-07:** Honest audit uncovers and **quarantines** the synthetic-frame `N`-label bug (`75/75` held-out groups). TermGrade corpus audit (`5,637` mixed trials) confirms ~100% false completion, `62.5%` near-miss failures (`≤2` tests), and `96.5%` naked stdout eyeballing. Across `30B` prequential SFT runs (`Muse-Glimmer-30B`), **per-sequence `1/L` length-bias law is causally proven in both directions** (`0.490` vs `0.486` pred; `0.774` vs `0.791` pred).
- **2026-12-07 to 12-08:** Completed `77` total promotional `$0` `Muse-Glimmer-30B` SFT runs (including `33` controlled TermGrade factorial/conditional-warrant/assertion runs, `0` eval/lockbox leaks) and trained **4 preserved open-weight `Qwen/Qwen3-8B` BF16 LoRA adapters** (`$7.82` Modal starter credits, `$0` cash; `LOCKBOX_57` untouched). Initial 19-trial autonomous screen is honestly classified **inconclusive** (`10/19` concurrency timeouts + hard-half task skew), while forensic trajectory analysis isolates **verification syntax without verification semantics** (5 tests executed, 4 blank outputs ignored, plan confabulated as proof, false completion confirmed twice; [weight-level-research.md](../research/weight-level-research.md)).
- **2026-12-08:** Active experimentation paused cleanly (`0` running cloud compute) to consolidate the scientific record, align public documentation, and prepare for funded autonomous evaluation and outcome-grounded RL.
