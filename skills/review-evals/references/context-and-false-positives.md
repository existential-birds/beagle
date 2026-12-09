# Context Calibration & False-Positive Guards

Use this reference during Step 4 (before finalizing severities) to ensure findings fit the eval's actual purpose and never turn empirical heuristics into brittle dogma.

## 1. Calibrating Rules by Eval Kind

Not every principle carries the same severity across every kind of eval system:

| Principle | Product Eval | Public / Private Benchmark | Automated Optimization Loop | Online Monitoring / Guardrail |
|-----------|--------------|----------------------------|-----------------------------|-------------------------------|
| **Error analysis & failure taxonomy** | **Major** if metrics are invented without real trace review | **Informational** for upstream benchmark tasks; **Major** if claiming benchmark = full product quality | **Major** if loop hill-climbs a scalar with zero failure-mode visibility or periodic trace audit | **Major** if monitoring tracks only generic scores with no failure taxonomy |
| **Binary Pass/Fail vs. Likert / composites** | **Major** for uncalibrated 1–5 Likert or opaque weighted composites | **Informational** if faithfully reproducing an upstream benchmark metric (e.g., pooled P/R/F1); **Major** for custom opaque composites | **Major** if single scalar hides severe regressions on critical sub-checks | **Major** for opaque quality scores without per-check drill-down |
| **Judge alignment (TPR/TNR vs. human labels)** | **Major** for unvalidated LLM judge gates | **Major** when substituting the upstream judge model/prompt/options without alignment validation; **Informational** if reproducing pinned upstream judge faithfully | **Critical/Major** if optimizing against an unvalidated or uncalibrated judge | **Major** for async judges; **Critical** for inline guardrails with unmeasured FPR |
| **Train/dev/test split & leakage** | **Critical** for prompt/test leakage in judge development | **Critical** for sandbox/ground-truth contamination or pilot/debug configs silently pulling from holdout; **Major** for dev/holdout entity/repo overlap | **Critical** for tuning on holdout or leaked pilot cases; **Major** for excessive holdout reuse or unstratified/high-overlap splits | **N/A** (unless training/validating an online classifier) |
| **Evaluator cost hierarchy** | **Major** for LLM judge replacing trivial code assertion | **Major** for LLM judge replacing deterministic checks in custom verifiers | **Minor/Major** if expensive judges bottleneck iteration where deterministic checks suffice | **Critical** for slow LLM judge placed synchronously as inline guardrail |
| **Saturated (100%) checks** | **Minor** if expensive judge stays in every-PR CI; valid for cheap code checks | **Informational** unless benchmark loses discriminative power | **Major** if optimizer hill-climbs a saturated or quantized metric | **Minor** if wasting monitoring spend |

## 2. Valid Patterns (Do NOT Flag)

| Pattern | Why It Is Valid |
|---------|-----------------|
| **Same model for task and judge** | Valid when the judge performs a scoped binary classification task AND is validated for TPR/TNR on a held-out human-labeled set. Only flag *missing validation* or recommend switching models if alignment actually fails. |
| **Cosine/embedding similarity or ROUGE in retrieval/diversity** | Valid for IR/RAG retrieval debugging, search/recommendation, or measuring output diversity. Only flag when used as a general LLM answer-quality gate. |
| **Generic metrics as exploratory trace filters** | Valid when explicitly used only to sort/surface candidate traces for human error analysis—not as release gates or primary KPIs. |
| **Deterministic assertions staying at 100% pass rate in CI** | Cheap code/schema/execution assertions are worthwhile regression safety nets even when saturated. Saturation warnings target expensive/slow LLM judges. |
| **Eval-driven development for crisp upfront constraints** | Valid for unambiguous policies or contracts (e.g., "never mention competitors", valid JSON schema, authorization preconditions). |
| **Multi-annotator workflows** | Valid for large organizations or multi-cultural/multi-lingual products, *provided* annotators label independently first, measure chance-corrected IAA (e.g., Cohen's Kappa), and run alignment sessions. |
| **Upstream benchmark metric/prompt fidelity** | An adapter intentionally reproducing a published benchmark's metric (e.g., pooled Precision/Recall/F1) or prompt while documenting non-comparability is valid—focus findings on *drift*, *parsing integrity*, *contamination*, *split hygiene*, and *substituted-judge calibration*. If upstream score comparability is already forfeited (e.g., swapped judge model or dropped sampling parameters), inherited prompt weaknesses (unstructured output, missing context, large batching) are **Minor** ablation candidates unless they cause active silent parsing corruption (**Critical**). |
| **Excluding incomplete trials from denominators when documented and surfaced** | Valid if the harness strictly distinguishes zero-finding completions from errored/incomplete trials AND forces error/completion counts to appear alongside scores. Flag only if errors are silently dropped or ignored by downstream decision logic. |
| **Small curated code-eval test sets** | Deterministic code assertions only need Pass/Fail coverage per rule and edge case—never demand 100–200 human labels for a regex or DB-state check. |

## 3. Common Reviewer Traps & Rationalizations

Check your draft findings against these traps before publishing:

1. **Infrastructure-only tunnel vision:** Finding 10 Docker/CLI/networking bugs while never reading the judge prompt, never checking whether judge alignment (TPR/TNR) is measured, and never checking split hygiene or metric validity. *Fix:* Enforce Gate G3 (all five lenses explicitly evaluated).
2. **Dogmatic checklist bashing:** Marking a benchmark harness `Critical` because it uses pooled F1 instead of pass-all, or flagging a scoring library because the repo lacks a web annotation UI. *Fix:* Check the Eval Kind table above and downgrade net-new tooling/process ideas to **Informational**.
3. **Confabulating missing validation without searching:** Claiming "no human validation exists" without searching the repo for calibration scripts, gold labels, test fixtures, or documentation. *Fix:* Run searches and cite the exact patterns and results (Gate 0).
4. **Assuming "same model" automatically equals "broken judge":** Repeating folk wisdom about self-preference bias instead of checking whether empirical human-label TPR/TNR alignment exists. *Fix:* Anchor the finding on missing validation, not model identity alone.
5. **Confusing net-new process recommendations with blocking code bugs:** Blocking a PR that fixes a scoring script because the team hasn't yet run a 100-trace open-coding workshop. *Fix:* Keep process/programmatic suggestions in **Informational** unless the PR claims to establish a quality gate or ships an unvalidated judge as a blocker.
6. **Ignoring silent measurement corruption:** Overlooking subtle scoring failures—accepted `length`-truncated judge outputs, loose regex extraction matching prose subscripts, dropped `temperature` parameters, silent fallback defaults, or zero-variance statistical margins—that quietly corrupt every downstream decision. *Fix:* Always trace raw judge output -> parser -> aggregator -> decision gate end-to-end.
