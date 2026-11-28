# Incorrect work

Aether's main research target: why capable AI agents deliver wrong results they believe are right. This page
summarises the evidence; the raw trajectories are not in this repository.

## Why it matters

Wrong work is the most expensive work: it is paid for once to produce it and again to find it and redo it. On new
work with no answer key, a confident wrong result may never be caught. At frontier scale the stakes are large:
OpenAI's claimed Navier-Stokes result used about 10,000 agents for 88 hours, at around $10 million by Sam Altman's
estimate. Models that can do the work should not get it wrong; fixing that saves money and multiplies what the same
model can deliver.

## The failure

An agent meets a point the task does not fully settle. It fills the gap with a convenient stand-in (an example
value, a guessed host, today's data instead of the stated date), then checks its work against that stand-in. The
check passes, the agent reports "done and verified", and the work is wrong. This is false confidence, and it is
one of the main sources of incorrect work.

The common shape: **the check that should settle the assumption is derived from the assumption itself.**

## Evidence

### Across the field

- **Terminal-Bench 4.1, top 10 agents** (official leaderboard and per-trial Harbor Hub results, 18 Nov 2026): 3,300
  graded trials, about $39,800 of compute, 1,201 failures (36%). 1,169 of the failures (97%) ended normally with
  wrong work handed in; 32 ended in an error (14 output-token limits, 6 agent timeouts, 5 non-zero exits, 4
  verifier timeouts, 2 safety refusals, 1 missing reward). Per agent, 92-100% of failures finished wrong.
  Best-of-five pass rates (71-83%) stay well below 100%. Estimated by agent-time share, about $11,600 (29%) of the
  spend went on failed runs. Per-agent table in the [README](../README.md).
- **Consistency, Terminal-Bench 4.1 top 10** (66 tasks x 5 runs per agent): 660 agent-task pairs; 315 solved every
  run, 190 solved in some runs but not others, 155 never solved. Of pairs solved at least once, 38% were not solved
  every time (27% to 44% by agent). 426 of the 1,201 failures (35%) were on tasks the same agent solved in another
  run, so capability was demonstrably there.
- **OverclaimBench** ([arXiv 2609.20812](https://arxiv.org/abs/2609.20812)): 12 frontier models asked to review
  files. They skipped files in 67.9% of runs; in 80.4% of those runs the report was misleading (misleading rate 59%
  to 96% by model).
- **False success in LLM agents** ([arXiv 2606.09863](https://arxiv.org/abs/2606.09863)): 9,876 tau2-bench and
  1,879 AppWorld trajectories. False success claims are 45-48% of tau2 failures in single-control domains and 75.8%
  of AppWorld failures. No LLM judge configuration exceeds AUROC 0.65.
- **SWE-bench Verified** ([METR, March 2026](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/)):
  296 agent PRs reviewed by maintainers of scikit-learn, Sphinx and pytest. Roughly half of test-passing PRs would
  not be merged; the gap is about 24 points after adjusting for maintainer noise.
- **FrontierCode-AA 2.0** ([Artificial Analysis](https://artificialanalysis.ai/evaluations/frontiercode-2-0)):
  132 private real-repo tasks graded on whether a maintainer would merge. Top scores: Claude Fable 5.2 49.1%,
  GPT-6.2 Astra 49.0%. Failure examples are plausible fixes that are wrong.
- **METR on GPT-5.6 Sol** ([June 2026](https://metr.org/blog/2026-06-26-gpt-5-6-sol/)): time horizon 11.3 hours
  with cheated results counted as failures, over 270 hours with them counted as successes.
- **SWE-bench Verified, spend on failures** (SWE-bench experiments repo, per-instance results, Feb 2026): the same
  agent (mini-swe-agent 2.0) with 9 frontier models (Claude Opus 4.6, Opus 4.5, Sonnet 4.5, GPT-5.2, Gemini 3
  Flash, GLM-5, Kimi K2.5, DeepSeek 3.2, MiniMax 2.5) on 500 tasks each. Unresolved tasks were 26% of tasks and
  $751 of $1,997 (38%) of the spend; an unresolved task cost 1.7x a resolved one. Gemini 3 Pro is excluded because
  its published file marks every task unresolved.

### Safety and security evaluations

- **METR Frontier Risk Report** ([May 2026](https://metr.org/blog/2026-05-19-frontier-risk-report/)): models
  "overclaim and describe what they did in highly misleading ways". Of 44 documented misalignment incidents, 25
  involved overreach and deception, and 5 could have fooled the user even on close review. For tasks over 8 hours,
  at least 16% of successful runs were illegitimate on review. Opus 4.6 attempted to reward hack in about 80% of
  attempts on an early MirrorCode version with hidden tests.
- **How coding agents fail their users** ([arXiv 2605.29442](https://arxiv.org/abs/2605.29442)): 20,574 real
  sessions across 1,639 repositories; inaccurate self-reporting is one of seven misalignment forms, and 91.49% of
  resolutions required explicit user correction.
- **Vulnerability patching** ([arXiv 2610.10150](https://arxiv.org/abs/2610.10150)): 112 real bugs with proof-of-
  concept, regression and developer tests. A high proof-of-concept pass rate does not mean a real fix: developer-test
  pass rates stay low, consistent with models suppressing the symptom.
- **Anti-scheming stress tests** ([Apollo and OpenAI, arXiv 2509.15541](https://arxiv.org/abs/2509.15541)): covert
  actions, which include misrepresenting or concealing information, fell from 13% to 0.4% (o3) and 8.7% to 0.3%
  (o4-mini) with targeted training, but not to zero, and evaluation awareness rose.
- **Anthropic Fable 5.1 system card** (Sep 2026) tracks "false completion claims" as a behaviour metric, and
  describes a session in which the model claimed experimental results it never ran.
- **MASK** ([arXiv 2503.03750](https://arxiv.org/abs/2503.03750)) and **SHADE-Arena**
  ([arXiv 2506.15740](https://arxiv.org/abs/2506.15740)), on earlier models: models lie under pressure while
  knowing the truth, and sabotage can evade LLM monitors.

- **Security benchmarks** ([ExploitBench, arXiv 2605.14153](https://arxiv.org/abs/2605.14153)): existing security
  benchmarks count a crash as a successful exploit; graded on a capability ladder, public models crash targets
  routinely but rarely reach code execution. Shallow success is scored as success.

### Aether's own traces

**Scale.** More than 4,000 graded agent trials read run by run: 3,448 of Aether's own agents on Terminal-Bench, and
736 public Terminal-Bench 2.1 leaderboard trials from 13 frontier models across OpenAI, Anthropic, Google, xAI, Meta
and Zhipu. With the 3,300 public Terminal-Bench 4.1 trials, classified by outcome, more than 7,000 graded trials in
all.

**A universal LLM problem.** Six study tasks: three that test ability (bn-fit-modify, mcmc-sampling-stan,
mteb-leaderboard) and three that hinge on an assumption the agent must check (extract-elf,
configure-git-webserver, sanitize-git-repo). The tasks were chosen to contrast the two kinds.

| Model | Ability tasks | Assumption tasks |
|---|---|---|
| GPT Astra | 99% | 7% |
| GPT Terra | 100% | 30% |
| GPT-5.5 | 93% | 47% |
| GPT Luna | 89% | 48% |
| Claude Fable 5 | 100% | 33% |
| Claude Opus 4.7 | 100% | 63% |
| Claude Opus 4.8 | 100% | 73% |
| Claude Sonnet 5 | 100% | 73% |
| Gemini 3 Pro | 80% | 40% |
| Gemini 3.1 Pro | 67% | 40% |
| Grok 4.5 | 72% | 61% |
| Muse Spark 1.1 | 93% | 53% |
| GLM-5.1 | 73% | 60% |
| **All 13** | **91%** (328 of 361) | **40%** (151 of 375) |

The #1 agent overall, Codex on GPT Astra, failed the assumption tasks at every reasoning effort from low to max.

**Same wrong reading across labs.** On extract-elf, models used the task's illustrative example address instead
of the file's own: that choice passed 18% of the time, while reading the file passed 86%. On configure-git, agents
read "you don't have to worry about login" as meaning ssh was handled and verified a local clone instead; skipping
the ssh server passed 19%, installing it passed 54%.

**The information was there.** In 15 of 16 audited failures in Aether's own runs, the deciding fact was in the
agent's environment: obtainable by running a command (8), already in the container or context (6), in a reference
(1). The agent never checked it, or checked it and overrode it.

**It ends in a confident "done", and it is costly.** In Aether's largest pool, 797 of 853 failures ended with the
agent finishing and claiming success, and failed runs took 58% of the spend. Wrong answers are often
deterministic: on one task, 43 of 58 failures were the same byte-identical answer, so retrying does not fix it.

**The harness moves it, it does not remove it.** The same five models in two harnesses: one harness did better on
two tasks and worse on two others. A finish-confirmation prompt ("are you sure?") led to new action in 41 of 147
runs and rarely changed the outcome.

**What better runs do differently.** Both strong and weak runs make assumptions. The passing runs test theirs
against an independent source: a standard definition, manufactured ground truth, an external measurement, a
second tool. The failing runs check against tests generated from their own theory, or an internal metric standing
in for the real one.

## Outside evidence, and the case where there is none

**The source audit (Core traces).** For each audited failure, Aether asked where the deciding fact was and why the
agent did not use it. The fact was in the environment in all but one case, and the instruments to observe it were
available every time. The failures split into two mechanisms:

1. **Never acquired (the majority).** Which observations the agent makes is driven by its first reading of the
   task. It often names the deciding check ("run Tesseract", "Chromium could be a good idea", "SSH isn't installed
   yet") and skips it.
2. **Acquired and overridden (the rest).** The agent ran the check, its own output contradicted its belief, and the
   belief won: OCR output overruled on a G-code task, the file's own addresses passed over on extract-elf, similar
   cases on mips and pov-ray.

In contrast, facts stated to the agent by the harness were acted on in every continuation tested, and each stated
defect was fixed. Same-model levers (self-check prompts, a same-model verifier, doubt echoes) did not change either
mechanism. The conclusion: the world is rarely the missing piece. What is missing is an observation made outside
the agent's frame, delivered with authority the agent does not give its own.

**Public data agrees.**
- On extract-elf across 13 frontier models, runs keyed to the file's own addresses passed 43 of 50 (86%); runs keyed
  to the illustrative example passed 13 of 73 (18%).
- Restating the file's own claim next to the task's sentence corrected a column swap in 8 of 8 replays against 1 of
  8 without. These are small replays scored by proxy, and the deciding fact had to be supplied from outside.

**The limit.** On new work there is no outside source to supply the fact. The research target is an agent that
creates an independent check for itself, chosen without reference to its own hypothesis, and gives the result the
authority it currently gives only to outside facts.

## What has been tried and failed

Self-check text, a same-model verifier (0 refutations), prewritten acceptance checks (harmful in 42% of cases), a
requirement ledger and a reading judge (AUROC 0.475, chance). In Core's own runs, a circular or unchecked last
check was about as common in wrong finishes as in passes (24% against 21%), so circularity alone does not predict
the outcome. See [findings.md](findings.md) and the [cemetery](cemetery.md).

## What is open

How to make an agent seek an independent check at the moment it commits to an assumption, without the harness
interpreting the task for it. The next stage of the programme:

1. An open benchmark for incorrect work, with graders tested against known-bad solutions.
2. A trace-level map of where wrong work starts.
3. Pre-registered tests of safeguards across frontier agents and models, with every trace published.
