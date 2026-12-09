---
name: review-evals
description: Reviews AI evaluation suites, LLM-as-a-judge pipelines, benchmarks, datasets, and scoring harnesses against empirical eval engineering principles (error analysis, binary pass/fail design, judge alignment and split hygiene, evaluator cost hierarchy, trace fidelity, and CI/production separation). Use when reviewing eval code, judge prompts, benchmark harnesses, scoring scripts, rubric definitions, synthetic data generators, or PRs that add or change AI evaluations. Not for comparing competing codebases against a spec (use llm-judge) or auditing 12-Factor agent app architecture (use agent-architecture-analysis).
---

# Review Evals

Review AI evaluation code, judge prompts, datasets, scoring pipelines, benchmarks, and optimization loops against empirical evaluation principles distilled from Hamel Husain and Shreya Shankar's [AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/).

> **Practitioner caveat:** These are sharp engineering principles about what works in most cases, not universal dogma. Calibrate every check to the eval's actual role (product eval, public/private benchmark, optimization loop, or inline guardrail) and distinguish real measurement flaws from intentional, documented tradeoffs.

## Arguments

- **Target** (optional): File path, directory, eval name, or branch diff to review. If omitted, inspect changed eval files since the base branch (`main`/`master`); if no diff exists, ask the user or review the eval directory named in context.
- **Output path** (optional): File path to write the review report. If omitted, output the report directly.

## Anti-Confabulation (Gate 0)

Before issuing **any** finding, lens rating, or verdict, echo the exact artifact you are judging, quoted from a source read freshly in the current turn:

- For a code, prompt, or config finding: the `file:line` and cited snippet read now (never recalled from earlier turns or inferred from filenames/READMEs).
- For an absence claim ("no human-label judge validation exists", "no retrieval IR metric exists"): the exact search pattern and result (or explicit list of files inspected) that proves the absence.

If your mental model differs from the freshly read source, **the source wins**. Any finding without a same-turn source anchor is invalid and must be dropped. Place exact `file:line` references, cited snippets, and absence-search commands/results directly inside each finding's `Issue:` bullet (and summarize file counts/scope in `## Eval Classification` without bloating the report).

## Hard Gates (Sequence)

Advance only when each gate's objective pass condition is satisfied:

| Gate | Pass condition |
|------|----------------|
| **G1 — Inventory & classification** | Every eval file in scope (harness, scorer, judge prompt, metric aggregator, dataset/split definitions, experiment/CI configs, and eval docs) is listed with path and line count and read in full. The target is explicitly classified by **Eval Kind**, **Evaluator Mechanisms**, and **Domain Archetypes**. |
| **G2 — Reference loading** | Always read [references/core-methodology.md](references/core-methodology.md) and [references/judge-and-data-hygiene.md](references/judge-and-data-hygiene.md). Read [references/domain-evals-and-ops.md](references/domain-evals-and-ops.md) whenever RAG, multi-turn, agentic/multi-step workflows, coding agents/benchmarks, CI/online monitoring, guardrails, or reporting/tooling appear. Read [references/context-and-false-positives.md](references/context-and-false-positives.md) before finalizing findings. |
| **G3 — Five-lens coverage** | Every one of the five eval-methodology lenses below has either (a) concrete `file:line` findings (`Gaps` for Major/Minor, `Critical` for blocking defects), (b) verified `Strong` status with cited evidence, or (c) an explicit `N/A` rationale tied to G1 classification. Do **not** let infrastructure/plumbing bugs crowd out methodology checks (such as judge alignment TPR/TNR, judge context hygiene, or split leakage). |
| **G4 — Verification protocol** | Load and apply the `review-verification-protocol` skill ([../review-verification-protocol/SKILL.md](../review-verification-protocol/SKILL.md)): verify each finding's anchor, evidence artifact, severity calibration, and `[FILE:LINE] ISSUE_TITLE` format. Downgrade requests for net-new infrastructure, annotation UIs, or brand-new datasets to **Informational** unless the reviewed code claims to implement them and fails. |

## Workflow

### Step 1: Resolve Scope & Read Files End-to-End

1. If reviewing a branch/PR diff, capture the changed files:
   ```bash
   BASE=$(for ref in main origin/main master origin/master; do
            git rev-parse --verify "$ref" >/dev/null 2>&1 && { echo "$ref"; break; }
          done)
   if [ -z "$BASE" ]; then
     echo "error: no main/master ref found (checked main, origin/main, master, origin/master)." >&2
     exit 1
   fi
   MERGE_BASE=$(git merge-base HEAD "$BASE") || {
     echo "error: git merge-base HEAD $BASE failed." >&2
     exit 1
   }
   git diff --name-only "$MERGE_BASE..HEAD"
   ```
2. If reviewing a directory or named eval, list all files under the target plus any shared judge bridge, metric aggregator, split files, experiment configs, and downstream consumers (such as tuning loops or CI workflows).
3. Read the actual judge prompts, parsing logic, metric formulas, split definitions, and configs in full — not just summaries or README prose.

### Step 2: Classify the Eval System

Record the classification before judging any principle:

- **Eval kind:** `Product eval` | `Public/private benchmark` | `Optimization/tuning loop` | `Online monitoring / guardrail`
- **Evaluator mechanisms:** `Code assertions / execution tests` | `LLM-as-judge / ML classifier` | `IR / similarity metrics` | `Human annotation / error analysis`
- **Domain archetypes:** `General / Q&A` | `RAG / document processing` | `Multi-turn conversation` | `Agentic / multi-step` | `Coding agent / code review` | `Abstention / uncertainty`

### Step 3: Evaluate Across All Five Lenses

Load the required reference files (Gate G2) and audit every lens systematically. Record evidence for each lens even when it passes.

| Lens | Core Question | Reference |
|------|---------------|-----------|
| **1. Grounding & Metric Validity** | Are metrics grounded in real failure modes (error analysis) rather than generic/similarity scores, uncalibrated Likert scales, opaque composites, saturated checks, or unacknowledged proxy-label gaps? | [references/core-methodology.md](references/core-methodology.md) |
| **2. Evaluator Hierarchy & Cost** | Does the suite use deterministic code/state/execution checks before LLM judges, fix obvious prompt/app bugs first, and avoid premature eval-driven development for unpredictable failures? | [references/core-methodology.md](references/core-methodology.md) |
| **3. Judge Design, Context & Alignment** | Is each judge scoped to one binary failure mode with minimal sufficient context, deterministic/logged settings, versioned prompts, and **empirical human-label validation (TPR & TNR)**? | [references/judge-and-data-hygiene.md](references/judge-and-data-hygiene.md) |
| **4. Splits, Leakage & Labeling Integrity** | Are train/dev/test splits isolated (including entity/repo leakage and holdout reuse limits), ground-truth labels human-validated, multi-annotator IAA measured, and synthetic data structured and bounded? | [references/judge-and-data-hygiene.md](references/judge-and-data-hygiene.md) |
| **5. Traces, Domain Rigor & Lifecycle Ops** | Are traces complete, scoring/parsing free of silent drops, RAG/agentic/multi-turn/coding checks architected cleanly, CI separated from online monitoring/guardrails, and reports drillable and honest? | [references/domain-evals-and-ops.md](references/domain-evals-and-ops.md) |

### Step 4: Filter False Positives & Calibrate Context

Consult [references/context-and-false-positives.md](references/context-and-false-positives.md) and apply `review-verification-protocol` ([../review-verification-protocol/SKILL.md](../review-verification-protocol/SKILL.md)). Specifically verify:
- You did not penalize a valid pattern (e.g., same-model judge *with* human-label TPR/TNR validation, IR similarity metrics inside retrieval evaluation, cheap deterministic assertions staying at 100% pass rate, or documented upstream benchmark constraints).
- You separated **code/methodology defects in existing artifacts** (Critical/Major/Minor) from **net-new process or tooling recommendations** (Informational).

### Step 5: Calibrate Severities

- **Critical (Blocking — Invalidates Eval Signal or Corrupts Measurement):**
  - Train/dev/test leakage, tuning/selecting prompts or models on the held-out test set, or benchmark ground-truth contamination (e.g., live network/remote access exposing answers).
  - Broken scoring/aggregation math, silent parsing fallbacks that turn malformed/truncated judge output into valid passes/matches, or silent exclusion of failed trials without surfacing error counts.
  - Unvalidated LLM-generated labels used as ground truth to validate a judge or score a benchmark.
  - Judge prompt missing essential evidence required to evaluate its own criterion.
  - Slow, non-deterministic LLM judge placed synchronously in a user-facing inline guardrail path without latency/FPR bounds or safe fallback.
- **Major (Should Fix — Misleading Signal, Unaligned Judges, or Structural Eval Flaws):**
  - LLM judge (or swapped judge model/prompt/parameters) used to gate releases or drive automated optimization with no human-label alignment validation (TPR & TNR on a held-out test set), or silently dropping determinism/sampling parameters without tracking variance.
  - Omnibus judge grading multiple unrelated failure modes in one call, fragile free-text parsing, uncalibrated 1–5 Likert scales, or opaque weighted composites that hide per-failure-mode regressions.
  - Generic off-the-shelf metrics (`helpfulness`, `coherence`, `fluency`) or text-similarity metrics (`ROUGE`, `BERTScore`, cosine similarity) used as primary quality gates outside IR/diversity.
  - LLM judge used where a deterministic code, database-state, or execution assertion directly checks the invariant.
  - Context rot (dumping full bloated traces into a narrow judge) or unpinned/untracked judge configuration across compared runs.
  - Significant entity/repo leakage across train/dev/test splits, or repeated reuse of a held-out test set in an automated optimization loop without overfitting controls.
  - Domain architecture flaws: RAG eval conflating retrieval and generation without IR metrics; agentic eval lacking end-to-end outcome checks or checking tool names without arguments/results/preconditions/state; abstention eval testing only answerable or only unanswerable cases; naive single-prompt synthetic data generation or unvalidated synthetic data in high-stakes domains.
- **Minor (Nice to Have — Efficiency, Rigor, or Maintainability Gaps):**
  - Saturated (100%-passing) expensive LLM judge run on every commit without difficulty refresh or cadence reduction.
  - Unversioned prompts outside source control, or static rules mixed inconsistently with dynamic task context across system/user prompts.
  - Multi-turn regression cases not simplified to single-turn or N-1 prefixes where conversation history is unnecessary.
  - Missing confidence intervals, sample-size context, or dataset-evolution non-comparability caveats in reporting.
  - Reporting that surfaces only an aggregate score without drill-down by failure mode or trace links.
- **Informational (For Awareness — Net-New Infrastructure, Process Advice, or Documented Tradeoffs):**
  - Recommendations to build net-new tooling (custom annotation UI, error-analysis sessions, private product-eval datasets, online product metrics).
  - Intentional, documented tradeoffs (e.g., an external benchmark adapter preserving upstream scoring formulas while documenting non-comparability).
  - Future cost/speed optimizations (distilling an aligned judge into a smaller model or lightweight classifier, active-learning trace sampling).

### Step 6: Emit the Review Report

Write the review (directly, or to the requested output path) using the exact structure below. Number issues sequentially across severities, include `Confidence: HIGH|MEDIUM` and `Principle:` on every finding, and base the Verdict solely on Critical and Major issues.

## Output Format

```markdown
## Eval Review Summary

[2-3 sentence overview of overall eval trustworthiness, primary methodology strengths, and blocking gaps]

## Eval Classification

- **Scope:** [paths or diff reviewed, with file count]
- **Eval Kind:** [Product eval | Public/private benchmark | Optimization loop | Online monitoring / guardrail]
- **Evaluators:** [Code assertions | LLM judge / classifier | IR / similarity | Human annotation]
- **Domain Archetypes:** [General | RAG | Multi-turn | Agentic | Coding / code review | Abstention]

## Lens Coverage

| Lens | Status | Key Observation |
|------|--------|-----------------|
| 1. Grounding & Metric Validity | Strong / Gaps / Critical / N/A | [1-line evidence-backed note] |
| 2. Evaluator Hierarchy & Cost | Strong / Gaps / Critical / N/A | [1-line evidence-backed note] |
| 3. Judge Design, Context & Alignment | Strong / Gaps / Critical / N/A | [1-line evidence-backed note] |
| 4. Splits, Leakage & Labeling Integrity | Strong / Gaps / Critical / N/A | [1-line evidence-backed note] |
| 5. Traces, Domain Rigor & Lifecycle Ops | Strong / Gaps / Critical / N/A | [1-line evidence-backed note] |

## Issues

### Critical (Blocking)

1. [FILE:LINE] ISSUE_TITLE
   - Principle: [Hamel/Shreya eval principle violated]
   - Issue: [Concrete defect anchored in freshly read code/prompt/config]
   - Why: [How this invalidates eval signal, hides failures, or biases decisions]
   - Fix: [Specific, actionable change]
   - Confidence: HIGH|MEDIUM

### Major (Should Fix)

N. [FILE:LINE] ISSUE_TITLE
   - Principle: ...
   - Issue: ...
   - Why: ...
   - Fix: ...
   - Confidence: HIGH|MEDIUM

### Minor (Nice to Have)

N. [FILE:LINE] ISSUE_TITLE
   - Principle: ...
   - Issue: ...
   - Why: ...
   - Fix: ...
   - Confidence: HIGH|MEDIUM

### Informational (For Awareness)

N. [FILE:LINE] SUGGESTION_TITLE
   - Principle: ...
   - Suggestion: ...
   - Rationale: ...
   - Confidence: MEDIUM

## Good Patterns Observed

- [FILE:LINE] [Verified eval-engineering strength worth preserving]

## Verdict

Ready: Yes | No | With fixes 1-N
Rationale: [1-2 sentences — only Critical and Major items block approval; Minor and Informational items do not]
```

## Re-Review Rules

On follow-up review passes after fixes are applied:
1. Verify only that previously flagged findings were resolved correctly.
2. Do not introduce unrelated new findings outside the modified lines.
3. Accept unfixed Minor and Informational items without re-flagging.

## References

Load on demand by reading the relative path:

- [references/core-methodology.md](references/core-methodology.md) — Error analysis grounding, binary Pass/Fail vs Likert/composites, generic & similarity metrics, evaluator cost hierarchy, abstention calibration, and stale/saturated evals.
- [references/judge-and-data-hygiene.md](references/judge-and-data-hygiene.md) — Scoped binary judges/classifiers, TPR/TNR validation against human labels, judge context hygiene, train/dev/test split isolation, human annotation/IAA, and structured synthetic data.
- [references/domain-evals-and-ops.md](references/domain-evals-and-ops.md) — Trace completeness, production sampling, RAG, document chunking, multi-turn, agentic & coding-agent evals, CI vs online monitoring, guardrails vs evaluators, and reporting/annotation UX.
- [references/context-and-false-positives.md](references/context-and-false-positives.md) — Calibrating across product evals vs benchmarks vs tuning loops, valid patterns not to flag, and common reviewer traps.
