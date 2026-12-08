# Research

Aether investigates why intelligent AI agents produce incorrect work when they already have the capability, tools, and information needed to succeed — spanning **failure science**, **evaluation science**, **model-level research**, and **harness engineering**.

## Read It in Five Minutes

1. **[weight-level-research.md](weight-level-research.md)** — Mechanistic probing, causal $1/L$ training dynamics, `77` `30B` prequential SFT runs, `4` preserved `Qwen3-8B` adapters, the verification-syntax-without-semantics forensic breakdown, and the next roadmap.
2. **[assumptionbench.md](assumptionbench.md)** — Controlled measurement of assumption-driven failures (`8/8` saw vs `0/8` acted; `5/6 → 1/6` preregistered pricing drop; 5-gate validity standard).
3. **[incorrect-work.md](incorrect-work.md)** — Empirical synthesis across `7,484` graded agent trials.
4. **[findings.md](findings.md)** & **[cemetery.md](cemetery.md)** — The five harness findings that survived, and the 32 mechanisms retired on evidence.
5. **[../notebook/timeline.md](../notebook/timeline.md)** — Full dated progression from late 2025 through December 2026.

## Everything in `research/`

| Document / Folder | Pillar | What It Covers |
|---|---|---|
| [weight-level-research.md](weight-level-research.md) | Model-Level Research | Small-model mechanistic falsifications, `1/L` causal length-bias proof, `30B` SFT screening lab, `Qwen3-8B` adapters, `toposort.py` forensic failure, strict epistemic audit, and RL/counterfactual roadmap |
| [assumptionbench.md](assumptionbench.md) | Evaluation Science | Task design, 5 validity checks, paired scoring, controlled backup & pricing experiments, L1/L2/L3 roadmap |
| [incorrect-work.md](incorrect-work.md) | Failure Science | Cross-lab, cross-benchmark evidence from >7,000 graded trials on confident wrong work |
| [findings.md](findings.md) | Harness Engineering | Five harness findings that survived measurement, with numbers and limits |
| [cemetery.md](cemetery.md) | Failure / Harness Science | 32 mechanisms retired on evidence and why each died |
| [run-loop-engineering.md](run-loop-engineering.md) | Harness Engineering | Run-loop defects uncovered by trajectory audit (observation, termination, context, provider, isolation) |
| [outer-loop.md](outer-loop.md) | Methodology | Four turns of the empirical loop: trajectory → named failure → eval → change → measured effect |
| [generations/](generations/) | Harness Engineering | Five harness generations leading to [Core Agent](https://github.com/mohamud1961/core-agent) |
| [postmortems/](postmortems/) | Epistemic Hygiene | Rate-limit storm, grader leak, held-out falsifier |
| [synthesis/](synthesis/) | Failure Science | Deep synthesis of 312 external agent runs: mechanism map, failure taxonomy, dossiers |
| [head-to-head.md](head-to-head.md) & [related-work.md](related-work.md) | Context | Head-to-head comparisons with caveats and relationship to published literature |
