# Core Evaluation Methodology

Check these principles whenever reviewing eval definitions, metrics, rubrics, test suites, or scoring scripts. Grounded in Hamel Husain & Shreya Shankar's AI Evals FAQ.

## 1. Error-Analysis Grounding

Error analysis is the highest-leverage step in AI evaluation: metrics should emerge from observed application failures, not generic templates or imagined bugs.

- **Expected process (for product evals):**
  1. **Dataset:** Gather a representative pool of real user traces (roughly 100 diverse traces as a working pool; synthetic data only to bootstrap before real traffic exists).
  2. **Open coding:** A domain expert ("benevolent dictator") manually reviews and writes free-text failure notes on at least ~30 traces before letting an LLM suggest labels, focusing first on the earliest upstream failure.
  3. **Axial coding:** Group raw failure notes into a concrete, application-specific **failure taxonomy** and count frequencies.
  4. **Iterative refinement:** Continue sampling and reviewing until **theoretical saturation** (new traces stop revealing new failure modes or changing definitions).
- **Criteria drift:** Writing a rigid, detailed rubric *before* inspecting real outputs blinds reviewers to unexpected failures. Rubrics should evolve from open coding and be revisited periodically.
- **Record non-model failures too:** Missing features, broken retrieval, bad UX affordances, or engineering bugs that degrade user utility belong in error analysis (even though many should be fixed directly as software bugs rather than monitored with an LLM judge). Defer root-cause analysis during initial annotation so observation stays unbiased.
- **Re-run cadence & model-selection discipline:** Re-run error analysis (~100+ fresh traces) after major prompt/feature changes, model switches, incidents, or metric drift (supplemented by ~10–20 weekly outlier traces). Do not fixate on model-switching bake-offs before error analysis shows the model is actually the bottleneck, and reserve automated prompt optimizers for last-mile tuning *after* validated evals exist rather than replacing early manual prompt authoring and open-coding-guided edits.
- **What to flag in reviews:**
  - Eval suites built solely around generic vendor metrics or imagined edge cases with zero link to observed failures or product requirements.
  - Complex query-type matrices invented upfront before inspecting whether failures actually cluster by query type (often failures cluster by capability—e.g., temporal reasoning or multi-source synthesis—across query types).
  - Automated prompt/system optimizers hill-climbing an ungrounded or static scalar metric without periodic error analysis to discover new failure modes.

## 2. Binary Pass/Fail vs. Likert Scales (1–5) & Composite Scores

- **Prefer binary Pass/Fail per failure mode:**
  - Forces decisive judgment instead of hiding ambiguity in middle values (3s and 4s).
  - Adjacent points on 1–5 Likert scales are subjective and inconsistent across annotators and require much larger sample sizes to detect real shifts.
  - Faster and cleaner to validate against human labels via TPR and TNR.
- **Measuring gradual progress without Likert:** Decompose complex quality into distinct binary sub-checks (e.g., "4 of 5 required facts present" via separate binary assertions) rather than rating "factual accuracy 1–5".
- **Combining multiple checks cleanly:**
  - **Pass-all rate:** An example passes only if it passes every check, paired with drill-down to each individual check's pass rate so readers see *which* failure drives regressions.
  - **Theme-grouped or severity-tiered pass-all:** Group checks by product theme (e.g., handoffs, scheduling) or release-blocking vs. tolerable failures.
  - **Avoid opaque weighted composite scores** (e.g., jumping from `3.2` to `3.7`) that mask which user-facing failure improved or regressed.
- **What to flag in reviews:**
  - 1–5 or 1–10 LLM judge rubrics without a concrete, calibrated justification (or with undefined boundaries between adjacent scores).
  - Weighted composite scores or single headline metrics reported without per-failure-mode drill-down.
  - Single-metric gates where improving one dimension silently masks regressions in a critical failure mode.

## 3. Generic & Off-the-Shelf Similarity Metrics

- **Generic quality metrics mislead as gates:** Off-the-shelf scores such as `helpfulness`, `coherence`, `fluency`, `conciseness`, or generic `hallucination` measure abstract qualities decoupled from real product failures. Passing them creates false confidence.
- **Text similarity metrics (`ROUGE`, `BLEU`, `BERTScore`, cosine similarity):** Generally unhelpful for judging open-ended LLM outputs—they miss critical semantic/factual/policy bugs (e.g., wrong appointment time, persona mismatch, violated refund policy) while penalizing valid paraphrases.
- **Valid exceptions (do NOT flag as wrong here):**
  - Embedding/cosine similarity or IR metrics used specifically for **retrieval/search/recommendation** optimization or debugging.
  - Average pairwise similarity used specifically to measure **output diversity**.
  - Generic metrics explicitly used only as **exploratory sorting/filtering signals** to surface interesting traces for human error analysis—never as release gates or primary quality KPIs.
- **What to flag in reviews:**
  - Generic quality metrics or ROUGE/BERTScore/cosine similarity wired into CI pass/fail thresholds, release gates, or optimization objectives for general LLM output quality.

## 4. Evaluator Cost Hierarchy & Eval-Driven Development

Not every failure deserves an automated LLM judge.

1. **Fix obvious bugs first:** Missing prompt instructions, formatting gaps, or straightforward application bugs should be fixed directly before building eval machinery around them.
2. **Deterministic code assertions first:** Schema/JSON parsing, regex checks, database/state verification, API response validation, and execution/unit tests are fast, cheap, reproducible, and require **no human-labeled validation set**.
3. **Reference-based / lightweight classifiers next:** Cheap to run and iterate when objective references or fast classifiers align with human labels.
4. **LLM-as-judge last:** High overhead (requires 100–200 labeled examples, validation splits, ongoing maintenance, latency, and API cost). Reserve for persistent, subjective generalization failures you will iterate on repeatedly.
5. **Skepticism toward Eval-Driven Development (EDD):** Writing evaluators before implementing and observing LLM behavior wastes effort because LLM failure surfaces are unbounded. *Exception:* crisp, unambiguous upfront constraints (e.g., "never mention competitors", valid JSON schema, authorization preconditions).
- **What to flag in reviews:**
  - LLM-as-judge evaluating an objective, deterministic property (JSON validity, tool arguments, exact DB state, string/policy keyword presence, test execution).
  - Heavy LLM judge suites built speculatively for hypothetical failure modes that have never been triggered (not even once via red-teaming).

## 5. Abstention & Uncertainty Calibration

When an AI system must refuse or express uncertainty instead of hallucinating, a one-sided eval is easily gamed.

- **Required test composition:** Both **answerable questions** (verifiable answer present in context or expected knowledge) and **unanswerable questions** (false premises, missing context, out-of-scope queries that tempt hallucination), roughly balanced with strong diversity and difficulty.
- **Binary Pass criterion:** The model must **both** answer the answerable cases **and** refuse the unanswerable ones. Answering an unanswerable question (fabrication) or over-refusing answerable questions fails calibration.
- **What to flag in reviews:**
  - Refusal/hallucination evals containing only unanswerable prompts (rewarding a model that refuses everything) or only answerable prompts (missing fabrication rate).

## 6. Saturated & Stale Evals

Eval datasets age as products, models, and user behavior shift.

- **100% pass rate warning:** Consistently passing 100% of examples on an **expensive** eval (such as an LLM judge) means the eval is saturated and yielding zero hill-climbing signal. Make the cases harder, reduce run cadence, or retire the eval.
- **Cheap checks exception:** Fast deterministic code assertions can remain in CI indefinitely even at 100% pass rate as inexpensive regression guards.
- **Evolution & comparability:** Updating an eval dataset intentionally breaks direct historical score comparability—that is expected because evals are dynamic challenges to hill-climb against. Long-horizon tracking belongs alongside stable **product metrics** (retention, task completion, acceptance rate, churn).
- **What to flag in reviews:**
  - Expensive LLM judges left running on every PR despite perpetual 100% pass rates, or benchmark/eval dashboards comparing scores across silent dataset/judge changes as if they were apples-to-apples.
