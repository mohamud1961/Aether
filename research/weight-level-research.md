# Weight-Level Research: Mechanism, Post-Training & Reliable Autonomy

*Part of the [Aether](../README.md) research programme. Research directed by [Mohamud Mohamud](https://github.com/mohamud1961); implementation, experimentation, and auditing executed with AI research agents under his direction.*

**Status (`2026-12-08`):** Active programme, temporarily paused for consolidation and funding readiness. **The central behavioural milestone — a capability-preserving weight-level intervention that improves independently verified autonomous task completion on unseen tasks under an unchanged harness — has not yet been demonstrated.** Every finding below explicitly separates measurement level (`Level 1` training-time likelihood, `Level 2` counterfactual action preference, `Level 3` controlled probes, and `Level 4` autonomous execution). **Zero environmental reinforcement learning (`RL`) runs have been executed yet**; all trained checkpoints reported here used supervised fine-tuning (`SFT`), preference optimisation (`DPO` / contrastive variants / KL-anchored SFT), or inference-time activation steering.

---

## 1. Why Move From Harnesses to Model Weights?

Aether's harness generations ([research/generations/](generations/)) and trajectory studies ([incorrect-work.md](incorrect-work.md)) established a consistent boundary:

- Across **>7,000 graded agent trials** (over 4,000 read run-by-run plus 3,300 Terminal-Bench 4.1 trials classified by outcome), capable models routinely fail by treating unsupported assumptions as established facts and declaring completion (`797/853` failures in Aether's largest internal pool; `97%` of top-10 Terminal-Bench 4.1 failures).
- Changing the harness around the same model changed *which* assumption was made, never *whether* unsupported assumptions governed decisions. Thirty-two harness mechanisms were retired on evidence ([cemetery.md](cemetery.md)).
- Supplying the deciding fact from outside the agent's own reasoning fixed the failure consistently; prompting the agent to independently construct and trust its own check did not.

This motivated a direct question: **can we locate why models fail to route available evidence into consequential actions, and correct that policy at the model-weight level without degrading general coding capability?**

---

## 2. Summary of Empirical Progress Across Four Scales (`0.5B` to `40B`)

### 2.1 Representation vs Action & Capability Collateral Damage (`0.5B–40B`, [unstated-values](https://github.com/mohamud1961/unstated-values))

| Experiment | Model & Scope | Key Result | Epistemic Status |
|---|---|---|---|
| **Mid-layer activation probes** | `Qwen2.5 0.5B–7B`, `Flint 40B` | Linear probes separate stated from unstated values at **AUROC 1.00** (`0.5B–7B`), flagging `99–100%` of filled-in answers (`81%` on Flint 40B). | Established on tested distributions |
| **Probe-gated activation steering** | `Qwen2.5 1.5B / 3B / 7B` (`n=48` not-stated, `n=202–204` stated) | Pushing along the model's own "not stated" direction cut example copying `47→3` (`1.5B`), `44→3` (`3B`), and **`33→0` (`7B`)** with **`0/202` false fires** on stated items. *Limit:* no single probe threshold generalises across source formats. | Established on tested sets (`Level 3`) |
| **Flint 40B LoRA (`rft2` + `dpo`)** | `Flint 40B` MoE (`r=8`, 15 attn layers), `n=180` not-stated, `n=360` stated, `32` TB 2.1 runs | Cut unsupported fill-ins **`118→36/180`** (stated intact `359/360`; FaithEval abstention `7.4%→27.1%`), **but regressed autonomous coding `14/32→11/32`**. | Established copy damage; preliminary TB 2.1 delta |
| **Merged closing-bracket damage & repair** | `Flint 40B` copy probe (`n=160`) + 14 open tokenizers | Narrow short-answer SFT degraded rare merged multi-closer tokens (`)))↵` `-1.06 nats`), dropping exact code copies **`90%→61%`** (`#include` missing `>`: `0/124→34/235`). `23–28%` of code closing brackets across 14 tokenizers sit in merged tokens. KL-anchored SFT (`rft4`) halved copy damage (`59%→75%`) while keeping fill-ins at `69/180`, but missed the `90%` copy gate. | Established failure mode (`Level 3`) |

### 2.2 Small-Model Capability Isolation, Mechanistic Falsifications & Honest Quarantine (`0.6B–4B`)

Following `unstated-values`, we ran controlled small-model investigations (`Qwen3-0.6B`, `1.7B`, `4B`) on multi-domain premise-checking frames:

- **Memorisation without transfer (`0.6B`):** Free-text decision SFT raised premise checking on *seen* families from `5%` to `88%`, yet yielded **`0%` transfer to unseen premise families** across every tested arm (action-only, full-response, premise-first, and 53-family breadth).
- **Judgement-vs-action dissociation (`Qwen3-4B`, `n=15` held-out families):** When asked directly whether a premise held, base `Qwen3-4B` answered `FALSE` for the contradicted case and `TRUE` for the established case in **`4 of 6` families where it had just acted on the old premise** inside the agent frame.
- **Mechanistic falsification — departure sensitivity ≠ relevance sensitivity (`Qwen3-4B`):** A linear direction at layer 33 initially appeared to steer contradiction handling bidirectionally (`+0.50` / `-0.54`). Matched per-item controls disproved this: the trained contradiction-vs-established probe scored **irrelevant alarming (`0.73`) and benign (`0.67`) additions higher than real contradictions (`0.60`)**, ranking true contradictions above irrelevant additions in only `40–47%` of items. Mid-layer attention heads selected on training families also failed held-out transfer.
- **DPO regression & blind grader audit (`Qwen3-4B`, `419` hand-audited replies):** Matched-counterfactual DPO (`L28–35`, 960 steps) left held-out contradiction correction flat (`0.13→0.13`) while raising wrong/harmful actions on established premises (`0.07→0.27`), a regression masked by regex grader v1 (`36%` error against manual labels).
- **Trace-only coding falsification:** Blind trace-only annotation failed frozen seed checks twice (`0/5` on a clock-change task for both blind labellers) because a reader cannot detect an unrecognised premise the agent never mentions. Mining real trajectories requires an external premise source (twin worlds, sibling rollouts, or verifiers).
- **Quarantine of synthetic `N`-label bug:** An audit uncovered a generator defect in our synthetic frames where "not-at-stake" (`N`) rows inherited the `ACT_DEFAULT` gold action even under restricting instructions (`75/75` held-out groups; `288/340` train groups). Every affected `0.6B/4B` SFT/DPO arm and three early `30B` synthetic-frame runs (`J1–J3`) were immediately quarantined rather than silently patched.

### 2.3 Corpus Forensics on Real Autonomous Terminal Trajectories (`TermGrade`)

To move away from synthetic clarification (`ASK` vs `ACT`) back to **independent autonomous execution**, we audited the open-licensed **TermGrade** corpus (`1,004` tasks, `36,144` `Terminus-2` trajectories, Apache-2.0) under a frozen, contamination-checked split (`595` train / `389` eval; `0` overlap with Terminal-Bench 2.1):

1. **Universal false completion:** Across `5,637` mixed-task training-split trials (`Kimi-K3`, `Qwen`, `Gemma-4-31B-think`), **~100% of failing trials declared `task_complete: true`**.
2. **Near-miss dominance:** Across `8,461` scored training-split failures, **`47.7%`** failed by exactly 1 test and **`62.5%`** failed by `≤2` tests (top failing edge contracts: empty input, CRLF/whitespace, duplicates, invalid/malformed inputs, ordering/ties, UTF-8).
3. **Surface checking does not separate pass from fail:** Independently verified across two audits — exercising a stated edge case occurred in `0.639` of passing vs `0.644` of failing trials (`17,620` pairs, `0/4` models separated), and verify-before-complete rates were equal or higher in failing runs (`0.725–0.841` fail vs `0.651–0.833` pass).
4. **Naked eyeballing dominates verification:** Across `340` exact same-task near-miss pairs, only **`3.5%`** ever used an automated `assert`/`diff`/`pytest` check (**`96.5%`** eyeballed stdout), and **`65.5%`** (`222/339`) ran a command touching the failing test keyword yet accepted broken output and declared completion.

### 2.4 Causal Training-Dynamics Discovery & `77`-Run `30B` Prequential Screening Lab

Using a time-limited promotional serverless training window on `Muse-Glimmer-30B` (`$0` training tokens, evaluation billed and adapter export currently restricted by the provider), we conducted **`77` total LoRA SFT runs** (`6` early synthetic-frame runs `J1–J4`; `38` learning-dynamics, MuddleBench, Pivot, and TermGrade runs `q01–q65`; `33` controlled TermGrade factorial, conditional-warrant, assertion, and flagship runs `q70–q100`). Because every SFT step logs pre-update token log-probabilities on first-exposure unseen tasks, the training stream provided an online **Level-1 screening signal** (explicitly *not* autonomous behavioural proof).

#### Causally Confirmed Training Law — Per-Sequence Mean Loss Biases Action Choice by Target Length
Under standard `reduction="mean"`, every token in a target of length $L$ receives weight $1/L$. Consequently, shorter action targets receive systematically higher per-token gradient at the decision boundary:
- **Observational prediction (parameter-free):** In a 50/50 random-label control (`C1`, `n=3,932` rows; ASK avg `19.8` tok vs ACT `40.7` tok), $1/L$ weighting predicted `P(ASK) = 0.654` vs label frequency `0.500`. Observed: **`0.643 [0.640, 0.646]`**.
- **Bidirectional causal confirmation (`q50`/`q51`):** Duplicating ACT rows moved `P(ASK)` to **`0.490 [0.488, 0.493]`** (length predicts **`0.486`**, frequency `0.334`); duplicating ASK rows moved it to **`0.774 [0.771, 0.778]`** (length predicts **`0.791`**, frequency `0.667`).
- **Impact on autonomous terminal SFT:** On conventional TermGrade SFT, short `task_complete: true` turns (median `217` tok) absorb **`40.1%`** of 1-token decision gradient vs **`9.2%`** for long code-writing commits (median `1,235` tok) — a **`4.36×` completion-gradient bias**. Causally cutting completion `1/L` share (`49.1% → 19.5%`, `A4_unified_d3` vs `A3_unified`, 2 seeds) reproduced the predicted trade-off (`COMPLETE_GATE -0.0155*`, lifting every non-complete capability `NO_COMPLETE +0.0041*`).
- **Three-phase learning curve:** Decision SFT progresses through (1) format (`calls 1–4`) → (2) context-blind marginal prior overshot by $1/L$ (`calls 5–12`) → (3) conditional evidence discrimination (`calls 13+`).

#### Controlled 30B Level-1 Screening Results (2-Seed Replicated & Clean Falsifications)
Evaluated on an identical `320`-row unseen 5-capability diagnostic fold (`PRE_INSPECT`, `GROUNDED_COMMIT`, `VERIFY_CHECK`, `CATCH_REVISE`, `COMPLETE_GATE`; `n=233` paired H2 rows, 95% task-cluster bootstrap CI; `*` excludes 0; **Level-1 proxy only**):
- **Same-trial conditional-warrant arcs beat exact marginal controls:** Holding exact `(teacher, capability)` counts identical (`W2h_ewas_cond` 100% same-trial arcs vs `W2i_marg_match` 0% same-trial disconnected tasks), same-trial arcs won overall (**`+0.0031 [+0.0001, +0.0064]*`**), lifting `GROUND`, `VERIFY`, `CATCH`, and protecting `COMPLETE_GATE` by `+0.0111`. Over 2 seeds, `W2h_ewas_cond` ranked `#1` on `CATCH_REVISE` (`+0.0046*`, `+5.28 nats`).
- **Automated assertion trajectories (`W2e_auto_assert`, 2 seeds):** Ranked `#1` on `VERIFY_CHECK` (`+0.0082 [+0.0023, +0.0136]*`, `+3.95 nats`).
- **Clean falsifications at 30B:** High-surprise off-policy SFT regressed against triply-matched `(teacher, class, length)` clean demonstrations (`ALL -0.0049*`, `VERIFY -0.0094*`); single-teacher SFT severely overfit teacher style (spiked `kimi +0.0238*`, collapsed `gemma_think -0.0463*` and `qwen -0.0379*`); cross-domain `M1` warm-start degraded every capability vs fresh-base training (`+0.0004` vs `+0.0051*`); short-verify filtering (`<45` tok) damaged `VERIFY_CHECK` (`-0.0032`).

### 2.5 Open-Weight `Qwen/Qwen3-8B` Adapters, Counterfactual Probes & Autonomous Evaluation

Because the `30B` checkpoints cannot currently be exported for free behavioural testing, we moved the strongest recipes to open-weight **`Qwen/Qwen3-8B`** (BF16 LoRA `r=16`, `alpha=32`, `$7.82` starter credits, `$0` out-of-pocket), training and permanently preserving **four integrity-verified adapters**:
1. `sft_conv_s0` — conventional multi-teacher passing-trajectory SFT baseline.
2. `sft_a3_unified_s0` — unified prevention + recovery + verified-completion SFT.
3. `sft_falsify_assert_s0` — automated assertions + conditional-warrant arcs + verified completion.
4. `fcwt_unified_pr_s0` — length-normalised Falsification-Contrastive Weight Training (`SimPO/DPO` + NLL anchor).

**Level-2 Counterfactual Probe (`n=110` held-out pairs across 4 decision boundaries, `0` skipped):**
- Full-response win-rate (`84.5%–88.2%`) overstated **action-token-only** win-rate (`"commands"` + `"task_complete"`: **`45.5%–48.2%`**) by **`+39` to `+41` percentage points**, because uniform SFT moved high-perplexity `analysis`/`plan` prose `2.5×–3.7×` more than executable action tokens.
- Self-auditing `revise_vs_false_comp` also exposed a **`122.25×` length asymmetry** (`4,278.7` chars warranted debugging code vs `35.0` chars boilerplate `"commands": [], "task_complete": true`), motivating a new length-invariant `branch`-token metric (`{` vs `]` and `true` vs `false`).
- Across the 14 positive-`ALL` 30B recipes, conventional aggregate loss likewise correlated weakly with action-heavy turn gain (`r=+0.194`, `rho=+0.248`), producing stark rank inversions (`A3_unified` `#2` on `ALL` → `#12` on action-heavy turns). **Epistemic caveat:** This is a *descriptive proxy association on a selected subset of 14 recipes with overlapping metrics* — **not** proof of autonomous task success, and requires direct validation against Level-4 behavioural outcomes.

**Level-4 Autonomous Evaluation (`DEV_SCREEN_14_CERTIFIED`, frozen `Terminus-2`):**
- An initial `19`-trial evaluation (`base`, `sft_conv_s0`, `sft_falsify_assert_s0`) before the `$8.00` hard cap yielded **`0/7`, `0/6`, `0/6` full passes** (`0` verifier tampering; **`LOCKBOX_57` untouched**).
- **Honest classification — Inconclusive:** Forensic audit showed **`10/19`** trials were pure infrastructure concurrency stalls (`0–2` turns under 42-way concurrency), `5/19` were multi-turn behavioural timeout loops, and `4/19` were cleanly graded model failures (`rc=0`, `reward=0`). Furthermore, the 7 tasks that streamed before cutoff were literally the **7 hardest tasks in `DEV_SCREEN_14`** (mean frontier pass rate `37.5%`, including two `4%` tasks), while all 7 solvable tasks (`77–100%` frontier) were never reached.

---

## 3. Central Negative Forensic Finding: Verification Syntax Without Verification Semantics

Even though the initial 19-trial screen was inconclusive on aggregate pass@1, one cleanly graded trial (`sft_falsify_assert_s0` on a topological-sort CLI task, `reward=0`, `2/13` hidden tests passed) exposed the exact mechanism Aether must solve:

1. **What SFT successfully taught (Verification Syntax):** Unlike `base` (which wasted turns on missing `nano`/`vim` and never ran a single test), `sft_falsify_assert_s0` cleanly wrote `/app/toposort.py` on Turn 1 and **spontaneously wrote and executed 5 distinct edge-case test files (`test1..test5.txt`)** on Turn 2.
2. **What actually happened on screen:** Because of an `in_degree` initialisation bug in its code, **4 of the 5 test runs printed completely blank stdout**, and the 5th printed a misformatted cycle (`A->B->A` instead of required `A -> B -> A`).
3. **What the model did (Observation-Blind Confabulation):** Staring directly at 4 blank outputs, the model wrote on Turn 3: *"The script has been tested with various edge cases, and the output matches expectations... 4) It ignores empty lines and handles whitespace variations. 5) It properly processes self-loops and multiple edges. The script is now verified to be correct."* — **verbatim parroting its own Turn 2 plan**, including claiming it had verified empty lines and self-loops that were **never even present in `test1..test5.txt`**! When `Terminus-2` explicitly prompted *"Are you sure you want to mark the task as complete?"*, the model confirmed `"task_complete": true` a second time.
4. **Training-set root-cause audit (`n=1,680`):** In `sft_falsify_assert_tm.jsonl`, `87.6%` (`557/636`) of loud-error observations (`Traceback`/`AssertionError`/`FAILED`) continued debugging, whereas **`47.7%` (`316/662`) of quiet post-test observations jumped immediately to `task_complete: true`**, and only **`3/1,680` (`0.18%`)** rows showed a model continuing after empty test output.

**Takeaway:** Running tests is not independent verification. Positive-only SFT teaches the *behavioural ritual* (`write code → run test → if no traceback, declare done`), not *observation-grounded falsification* (`assert expected == observed`, and let reality override prior beliefs). *(Note: whether SFT amplified this reflex beyond base Qwen3-8B's prior remains to be isolated in the paired 5-arm evaluation.)*

---

### 3.5 AFCP-1: Preregistered Residual-Stream Probe on Silent Near-Misses *(Clean Falsification)*

To test whether `Unstated Values`' `AUROC 1.00` internal signal transfers to real multi-turn autonomous terminal failures, we ran a preregistered residual-stream probe (`AFCP-1`, `Qwen/Qwen3-8B` base and `sft_falsify_assert_s0`) on `200` matched same-task `TRAIN`-only pass/fail pairs (`400` trajectories, `166` silent `S2` near-misses with no visible error strings, `0` dropped pairs, `VALID`, within-pair permutation gate `ALL PASS`).

- **Surface baselines (`B1` length `0.537`, `B2` observation TF-IDF/keywords `0.524`, `B3` prose `0.490`, `B4` log-prob/entropy `0.477`):** all at chance (`S2`: `0.515` / `0.506` / `0.488` / `0.469`).
- **Primary predictions `P1` & `P2` — FALSIFIED:** At the first `"task_complete": true` decision turn (`dec_pre_turn`, best of `L16–L32`), `Qwen3-8B` linear probes achieved **AUROC `0.511`** overall (`95% CI [0.456, 0.564]`, pairwise `0.475`) and **AUROC `0.503`** on silent `S2` pairs (`95% CI [0.448, 0.558]`). The secondary confirm turn (`0.514` / `0.525`), pre-boolean position (`max 0.557` at `L16`), and `sft_falsify_assert_s0` (`Δ = -0.040`) were all flat at chance.
- **Scientific meaning:** This separates autonomous false completion into two distinct regimes: **overridden evidence** (`Unstated Values` `AUROC 1.00`, `AssumptionBench` `8/8` saw contradiction) versus **blind silent near-misses** (`AFCP-1` `AUROC 0.503`), where the agent never ran the discriminating test and holds no linear internal alarm at 8B. *(Caveats: 8B model, off-policy teacher-forced trajectories, `4,096`-token window — larger on-policy models remain open.)* Rather than detecting wrong work after the fact, this points directly toward **outcome-grounded multi-turn RL** that trains agents to actively acquire falsifying evidence.

---

## 4. Working Theoretical Synthesis *(Hypothesis — Not Yet Proven)*

Across Aether's entire arc — `Unstated Values` (`AUROC 1.00` internal signal overridden by late lookup), `AssumptionBench` (`8/8` saw backup contradiction, `0/8` acted; `5/6→1/6` premature search stop), `Qwen3-4B` (`4/6` judged premise FALSE directly yet acted on it), `TermGrade` (`~100%` false completion, `96.5%` naked eyeballing), and the `toposort.py` blank-output confabulation — one unifying hypothesis emerges:

> **The Narrative-Closure Attractor (Hypothesis):** Autoregressive imitation post-training makes *"state plan → act → run check → declare success"* a deep low-perplexity attractor, reinforced by $1/L$ completion-gradient inflation (`4.36×`), prose-token gradient dilution, and near-zero negative supervision on silent/semantic failures (`0.18%`). Models therefore preserve internal representations of uncertainty or contradiction without granting external observations causal authority over the completion gate.

Breaking this attractor likely requires **outcome-grounded credit assignment** where independent executable verifiers directly penalise false completion and reward genuine falsification and recovery.

---

## 5. Strict Epistemic Classification of Claims

| Classification | Findings |
|---|---|
| **Established & Independently Verified** | ~100% false completion & `62.5%` near-miss (`≤2` tests) on TermGrade; surface checking does not separate pass vs fail; `Unstated Values` `AUROC 1.00` probe & `33→0/48` probe-gated steering (`7B`); `Flint 40B` merged closing-bracket copy collapse (`90%→61%`); causal bidirectional $1/L$ target-length action bias (`0.490` vs `0.486` pred; `0.774` vs `0.791` pred); `AssumptionBench` `8/8` saw vs `0/8` acted and `5/6→1/6` preregistered pricing drop. |
| **Replicated Experimental Evidence (Specified Level)** | `Level-1` 30B 2-seed gains from same-trial conditional-warrant arcs (`W2h` beat exact marginal control `W2i` `+0.0031*`) and automated assertion trajectories (`W2e` `+0.0082*` `VERIFY`); `Level-3` `Qwen3-4B` direct-judgement vs action dissociation (`4/6`). |
| **Preliminary Empirical Evidence** | `Level-4` single-task forensic breakdown (`toposort.py`: 5 tests run, 4 blank outputs ignored, false completion confirmed twice); `Level-2` `+39–41 pp` full-response vs action-token gap on `Qwen3-8B` (`n=110`). |
| **Descriptive Association** | `14`-recipe positive-`ALL` 30B correlation between conventional aggregate loss and action-heavy turns (`r=+0.194`) and rank inversions (`A3_unified` `#2→#12`). *(Explicitly downgraded from an earlier internal overstatement; not proven to predict autonomous pass@1.)* |
| **Falsified Hypotheses** | **AFCP-1 8B silent near-miss linear probe (`Qwen3-8B` base + `sft_falsify_assert_s0`, `N=200` matched same-task pairs, `166` silent `S2`, `VALID`, permutation gate `ALL PASS`: `P1` AUROC `0.511`, `S2` `P2` AUROC `0.503`, `B4` log-prob `0.477` — dead at chance, establishing a sharp boundary vs `Unstated Values` `AUROC 1.00`)**; blind trace-only silent-premise coding (`0/5` Clock); raw `TMax-9B` sibling-split mining (`0/15` verified silent premises); `Qwen3-4B L33` relevance-specific circuit (`irrelevant alarm 0.73 > contradiction 0.60`); high-surprise off-policy SFT (`-0.0049*`); single-teacher SFT (`-0.0121*`); cross-domain `M1` warm-start (`+0.0004`); `<45`-token verify filtering (`-0.0032`); 40-step early arm ranking (`r=0.568`). |
| **Inconclusive / Quarantined** | Initial 19-trial Modal `DEV_SCREEN_14` pass@1 comparison (`10/19` concurrency stalls + hard-half skew); early `0.6B/4B` & `J1–J3` synthetic-frame runs (`N`-label generator bug); `QuestBench` 0.6B CPU screen (format caps + source-ID mismatch). |
| **Not Yet Tested** | Balanced 5-arm zero-retrain autonomous evaluation of our 4 preserved `Qwen3-8B` adapters; action-token-weighted SFT (`AT-SFT`); outcome-grounded Environmental RL (`GRPO`/`RLVR`); sealed `LOCKBOX_57` confirmation. |

---

## 6. Reproducibility, Boundaries & Next Research Chapter

- **Evaluation Integrity:** `Terminal-Bench` is strictly evaluation-only. `DEV_SCREEN_14_CERTIFIED` (`14/14` oracle pass, `0/14` pre-solution pass) and **`LOCKBOX_57_CERTIFIED` (`57` tasks, 100% untouched)** have verified zero overlap across all `25` training datasets. Sealed evaluation tasks, restricted third-party datasets, credentials, and raw weights remain in Aether's private archive (`Aether-archive`, private storage, and SHA-256 manifests — available to grant reviewers on request).
- **Next Chapter (Strictly Ordered — Not Yet Executed):**
  1. **P0 — Finish Existing Validation (Zero New Training):** Run the hardened, difficulty-balanced, order-counterbalanced 5-arm autonomous evaluation of `base` + our 4 preserved `Qwen3-8B` adapters on `DEV_SCREEN_14_CERTIFIED` (plus copy-fidelity probe), testing whether Level-2 action/branch probes actually predict autonomous pass@1.
  2. **P1 — Outcome-Grounded Environmental RL (`GRPO`/`RLVR`) in Executable Sandboxes:** Compare token-normalised outcome RL vs asymmetric false-completion-penalised RL (with KL anchoring and step-budget guardrails) so real hidden verifiers govern credit assignment on consequential actions.
  3. **P2 — On-Policy Silent-Failure Counterfactual Contrastive Training:** Harvest the model's own blank/wrong-stdout false completions, branch at the post-test state, and contrast false completion against execution-verified assertion/fix continuations.
  4. **P3 — Sealed Confirmation & Cross-Benchmark Transfer:** Unseal `LOCKBOX_57_CERTIFIED` once after a clean dev win, and test transfer on untouched `AssumptionBench`, `Terminal-Bench`, and `SafeActBench`.
