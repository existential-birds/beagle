# Judge Design, Validation & Data Hygiene

Check these principles whenever the reviewed system includes an LLM-as-judge, ML classifier evaluator, human annotation pipeline, train/dev/test splits, or synthetic data generator.

## 1. Scoped Binary Judges & Classifier Selection

Treat an LLM judge as a **binary classifier** for a single, concrete failure mode.

- **One failure mode per judge:** The most common cause of human-judge disagreement is asking one judge prompt to evaluate overall quality or catch multiple unrelated failures simultaneously. Split multi-axis judges into focused binary judges (each returning Pass/Fail for one well-defined error).
- **Structured, unambiguous output:** Require a crisp, parseable Pass/Fail verdict (e.g., structured JSON schema / enum field) rather than parsing incidental tokens out of free-form prose with loose regexes. Reject truncated outputs (e.g., `max_tokens`/`length` stop reason) and malformed responses explicitly—never coerce parse failures into Pass or empty match arrays.
- **Model selection strategy:**
  - Start with a capable model to establish strong alignment with human labels quickly.
  - Once aligned, optionally benchmark smaller, faster, or cheaper models—or traditional classifiers (e.g., logistic regression, fine-tuned encoders, fast zero-shot classifiers)—against the same human labels to trade off accuracy, cost, and latency.
  - **Same-model judge is acceptable when validated:** Using the same model family for the main task and a scoped binary judge is usually fine because classification is a different task from generation. **Do not** reflexively flag same-model bias if the judge is empirically validated with high TPR/TNR on a held-out human-labeled test set. Flag missing validation, or recommend testing an alternate model *when alignment fails*.
- **Determinism & pinned judge configuration:** Record and pin judge model, provider, reasoning/effort level, and sampling parameters (`temperature`, etc.). Flag bridges or wrappers that silently drop `temperature` or other sampling controls without documenting the resulting variance.

## 2. Human-Label Validation (TPR & TNR)

Never trust an automated judge or classifier without validating it against human-labeled examples.

- **Required alignment metrics (where Positive = error/failure present):**
  - **True Positive Rate (TPR / recall):** Fraction of actual human-labeled failures caught by the judge. Prioritize high TPR when missed failures are costly.
  - **True Negative Rate (TNR / specificity):** Fraction of good outputs correctly passed by the judge. High TNR prevents false-alarm fatigue—especially critical when failures are rare, because even a 5% false-alarm rate floods reviewers with noise.
- **Why raw accuracy misleads:** Under class imbalance (e.g., 5% failure rate), a judge that always predicts "Pass" achieves 95% accuracy while catching 0% of failures (`TPR = 0%`).
- **Bias-corrected failure-rate estimation:** Once TPR and TNR are measured on the held-out test set, observed judge failure rates on unlabeled traffic can be corrected to estimate the true system failure rate.
- **Debugging disagreement before prompt tuning:**
  - Manually inspect judge-vs-human disagreements *before* running automated prompt optimization (such as GEPA or meta-prompting loops).
  - Disagreements frequently stem from missing judge context, ambiguous failure definitions, or inconsistent human labels—none of which prompt tuning can fix honestly.
- **What to flag in reviews:**
  - An LLM judge gating CI/releases or driving an automated optimization loop with zero human-labeled alignment evidence (no TPR/TNR, no calibration dataset, no disagreement review).
  - Swapping a benchmark's upstream judge model, prompt, or sampling options without validating alignment between the substitute judge and human labels.
  - Reporting only raw accuracy (or F1 alone) for a judge on imbalanced data without separating TPR and TNR.
  - Running automated judge prompt optimization directly without manual disagreement inspection or a held-out test set.

## 3. Judge Context Hygiene & Prompt Discipline

- **Minimal sufficient context:** Feed each judge *only* the parts of the trace required to decide its specific failure mode.
  - **Too much context (context rot):** Dumping entire multi-step traces or unrelated retrieved documents into every judge by default degrades accuracy and inflates cost.
  - **Too little context (missing evidence):** Omitting the source document, tool output, diff hunk, user constraint, or policy needed to verify the claim makes truthful grading impossible (**Critical**).
  - Validate context selection via ablation against human labels (remove a field; if alignment holds or improves, leave it out). Only give a judge a search tool over oversized traces when unavoidable, since it adds cost, latency, and variance.
- **Prompt versioning & structure:**
  - Store judge and application prompts in Git alongside evaluation code so prompts, schemas, and code deploy and review atomically (avoid unversioned UI-only prompt drift).
  - Place static instructions, role definitions, output schema, and standing constraints in the **system prompt**; place dynamic trace data, task inputs, and few-shot examples in the **user prompt** (when unsure, prefer the user prompt for portability and debugging; verify model-specific behavior empirically).

## 4. Dataset Splits, Leakage & Sample Sizing

- **Three-way split for prompt-based judges & zero-shot classifiers (target ~100–200 labeled examples per failure mode):**
  - **Train (~10–20%):** Examples eligible for inclusion in a judge prompt (few-shot exemplars) or zero-shot classifier prompt. *(Supervised ML classifiers trained from scratch or fine-tuned typically require a larger training split and more labeled data.)*
  - **Dev (~40–45%, ideally 30–50 Pass + 30–50 Fail):** Used iteratively to inspect disagreements, edit prompts, tune thresholds, or pick models/classifiers.
  - **Test (~40–45%, ideally 30–50 Pass + 30–50 Fail):** Held strictly untouched until development is complete for one final generalization check.
- **Indirect overfitting:** Every round of inspecting dev errors or choosing prompts/models based on dev scores leaks information into the evaluator—even when dev examples never appear inside the prompt. Reusing a held-out test set repeatedly inside an automated optimization loop turns it into a dev set and invalidates generalization claims.
- **Entity / group leakage:** Splitting related items (same repository, same user/account, same document, same multi-turn session) across train/dev and test inflates held-out scores when style or domain conventions carry over.
- **Code-based eval sizing:** Deterministic checks do not need 100–200 human labels—they need coverage: Pass and Fail cases for every rule condition plus known edge cases.
- **Repeatable CI/product eval set sizing:** Commonly starts from error-discovery failures and grows to ~100+ examples covering core workflows and confirmed regressions while staying cheap enough to run regularly.
- **What to flag in reviews:**
  - **Critical:** Dev or test examples included in judge prompts; prompts/models/hyperparameters tuned directly on the held-out test set; pilot/debugging configs that silently pull from the holdout set.
  - **Major:** Automated tuning loops that repeatedly evaluate and branch decisions on the same holdout split without strict reuse limits or fresh holdout rotation; heavy entity/repository overlap across dev and holdout splits without acknowledgment or stratification; tiny imbalanced validation sets (e.g., 3 failing examples) used to claim judge reliability.

## 5. Human Annotation & Ground-Truth Integrity

- **Benevolent dictator default:** For most teams, a single domain expert owning quality standards avoids committee paralysis and inconsistent labels.
- **Multi-annotator rigor:** When multiple annotators are genuinely required (scale, cultural/linguistic breadth), require **independent labeling before discussion**, measure chance-corrected **Inter-Annotator Agreement (Cohen's Kappa)**, hold alignment sessions to update the rubric with concrete rules/examples, and relabel disputed cases.
- **No unvalidated LLM ground truth:** Never use unverified LLM-generated labels as ground truth for validating judges or benchmarks. LLMs may assist with first-pass axial clustering, mapping new traces to human-defined failure modes, suggesting prompt edits, and analyzing label patterns—but humans must own initial open coding, taxonomy validation, ground-truth labels, and root-cause analysis.
- **Outsourcing & language/sensitivity guards:**
  - Skeptical of outsourcing core error analysis (breaks product intuition and tacit knowledge); exceptions are purely mechanical checks after internal rubric lock, product-agnostic tasks like translation, or embedded domain SMEs.
  - Non-native/machine-translated reviews miss cultural tone and idiom; flag cross-lingual evals lacking a culturally fluent reviewer.
  - For sensitive data, prefer in order: (1) permitted real subset, (2) in-workflow domain-expert verification over intermediate evidence, (3) verified redaction preserving evaluated behavior, (4) synthetic data only as last resort.

## 6. Synthetic Data Discipline

- **Structured two-step generation:** Never generate eval inputs with a single naive prompt ("give me 50 test queries")—it produces generic, repetitive data.
  1. Define **dimensions** grounded in failure hypotheses (e.g., persona, constraint complexity, mood, prior context).
  2. Author ~20 **tuples** manually first to build intuition.
  3. Scale in **two separate steps**: (a) generate structured dimension tuples (cross-product + filter when most combinations are valid; direct generation when many are invalid), then (b) convert each tuple into a natural-language query in a separate prompt.
  4. Run queries through the **real end-to-end system** to collect full traces for error analysis.
- **Five high-risk failure zones for synthetic data (flag if unvalidated against real data):**
  1. Complex domain-specific artifacts (legal filings, medical records, intricate technical forms).
  2. Low-resource languages or dialects.
  3. Domains where synthetic realism cannot be verified.
  4. High-stakes domains (medicine, law, emergency response).
  5. Underrepresented user groups (training-data bias amplification).
- **Prevalence warning:** Synthetic data can probe edge cases and bootstrap error analysis, but it **cannot** measure how frequently failures happen in production. Flag any report treating synthetic pass/fail rates as production incidence estimates.
