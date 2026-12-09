# Traces, Domain-Specific Evals & Operational Lifecycle

Load this reference whenever the reviewed eval involves trace logging, production sampling, RAG, document processing, multi-turn conversations, agentic/multi-step workflows, coding agents/benchmarks, CI/CD, online monitoring, guardrails, reporting, or annotation tooling.

## 1. Trace Fidelity & Sampling

- **Complete trace requirement:** A trace must capture the full journey from initial user input through every intermediate step (messages, retrieved documents, tool calls with exact arguments and responses, multi-agent hops with shared trace/session ID and sequence order, database/state mutations, and human handoffs through final resolution).
- **First upstream failure:** In long or multi-step traces, errors compound. Error analysis and diagnostic tooling should surface the **first upstream failure** rather than drowning reviewers in cascading downstream symptoms.
- **Production sampling discipline:** Combine exploratory and targeted methods:
  - *Random* (broad exploration; **always keep some random traces in every batch** to discover unknown failure modes).
  - *Clustering* (diverse coverage across topic/persona clusters).
  - *Data analysis / outliers* (extreme latency, length, step counts, retries—note extremes do not guarantee quality errors).
  - *Classification* (flagged by existing evals/guardrails—only catches known patterns).
  - *User feedback* (thumbs-down/complaints—misses unreported silent failures).
  - *Targeted sampling* for rare failures (specific tool sequences, retries, known input shapes) and *active learning* (using fresh labels to pick the next most informative traces).
- **External harness / plugin traces:** When running inside another agent harness with partial visibility, combine local tool-call logs with explicit user-triggered feedback/session-export flows rather than expecting always-on full telemetry.
- **What to flag:**
  - Traces that log only final user/assistant text while dropping retrieved chunks, tool calls/args/results, or intermediate agent hops.
  - Multi-agent workflows lacking a shared trace/session ID or step ordering to reconstruct execution paths.
  - Production sampling pipelines that inspect *only* negative user feedback or *only* existing evaluator flags with zero random sample.

## 2. RAG & Document Processing Evals

- **Separate retrieval from generation (critical for RAG):**
  - **Retrieval (search problem):** Evaluate first with Information Retrieval metrics (`Recall@k`, `Precision@k`, `MRR`) over query-to-relevant-document pairs (which can be reverse-generated from corpus facts). Debugging generation before verifying retrieval wastes time.
  - **Generation:** Evaluate separately using error analysis and validated binary judges covering context relevance (`C|Q`), faithfulness/grounding to retrieved context (`A|C`), answer relevance (`A|Q`), plus domain-specific failure modes discovered in traces. Never drop off-the-shelf RAG judge prompts into production without human-label validation.
- **Document processing chunk-size alignment:**
  - **Fixed-output tasks** (extract one clause/number, answer one targeted question): prefer larger, focused chunks (filtering out distracting irrelevant text to avoid middle-of-context attention loss).
  - **Expansive-output tasks** (exhaustive extraction, section-by-section summarization): prefer smaller chunks respecting structural boundaries + map-reduce aggregation.
  - Treat chunk size as a hyperparameter validated experimentally, not a hardcoded universal constant.
- **What to flag:**
  - RAG evals that score only end-to-end final answers without measuring retrieval quality separately.
  - Off-the-shelf RAG faithfulness/relevance judge prompts used unvalidated against domain-specific human labels.
  - Naive vector-only retrieval assumptions in code/complex domains where hybrid or agentic search is required.

## 3. Multi-Turn, Multi-Step & Agentic Evals

- **Two-phase agentic evaluation:**
  1. **End-to-end task success (black box):** Did the agent achieve the user's goal under a precise success rule? Record the first upstream failure during error analysis.
  2. **Step-level diagnostics (white box, once error analysis identifies hotspots):** Tool choice, parameter extraction, error handling (empty results / API errors), context retention across turns, goal checkpoints, and efficiency (steps, latency, tokens).
- **Four-part tool-call verification + preconditions:** Test (1) tool name, (2) arguments, (3) tool response/error handling, and (4) **resulting state** (e.g., DB record actually updated before telling the user it succeeded)—plus **authorization and preconditions** (did the user approve; were required checks run?). Use deterministic code assertions wherever objective.
- **Transition failure matrices:** For multi-step/multi-agent/tool flows, map `(last successful state) × (first failure state)` to reveal where failures cluster instead of reading aggregate pass rates blindly.
- **Multi-turn debugging & test design:**
  - Reproduce failures with the **simplest test that still fails**—collapse a turn-4 failure into a single-turn test first to prove whether conversation history actually caused it.
  - Prefer **N-1 prefix testing** (real conversation prefix + test turn N) when feasible over fully synthetic user-simulator conversations; use simulated users when open-ended multi-turn dynamics must be probed.
- **Human handoffs:** Traces must continue past AI handoff through human resolution. Evaluate handoff necessity (too early / too late), transferred context adequacy, wait time, and handoff rate.
- **What to flag:**
  - Agent evals that check only intermediate tool calls without verifying end-to-end task outcome—or check only tool invocation names without verifying arguments, tool success, resulting state, or authorization/preconditions.
  - Multi-step workflow evals measuring only output formatting while ignoring process/state failures or lacking stage-level diagnostics.
  - Heavy multi-turn simulated-user tests used for failures that reproduce in a single turn.

## 4. Coding Agent & Benchmark Evals

- **Scope match:** Public benchmarks (e.g., SWE-bench, Terminal-Bench, code-review benchmarks) help compare broad foundation/agent capability as a starting point; narrow or domain-specific workflows need private real-task benchmarks plus product error analysis.
- **Deterministic execution first:** Start with clearly specified tasks in a stable, isolated environment where unit/integration tests verify outcomes directly. Then layer targeted checks for qualities tests miss (over-engineering, net new LOC/complexity, edit scope, user interaction).
- **Benchmark integrity & honesty:**
  - **Isolation & anti-contamination:** Execution sandboxes must prevent the evaluated agent from reaching live remotes, git history/PR comments, or ground-truth files.
  - **Pinning & comparability:** Pin dataset revision, harness/SDK versions, model/effort slots, and environment settings; explicitly block or warn against comparing scores across changed judges, slots, or dataset revisions.
  - **Transparent failure accounting & retries:** Never silently drop incomplete/errored trials from denominators without reporting completion/error counts alongside headline scores. Flag automatic retry settings that delete first-attempt failure directories (destroying error-analysis traces) or mask transient instability without recording retry counts in summary metrics.
  - **Small-sample multi-round statistical gates:** When gating decisions on a small number of repeated rounds (e.g., `R = 2–5`), check that significance/regression margins account for small-sample degrees of freedom (e.g., Student-t / Welch quantile or chi-squared SD upper bound) and enforce a non-zero noise/quantization floor so tied rounded rounds cannot collapse the margin to `0.0`.
  - **Proxy-label honesty:** Benchmarks scored against historical human comments or partial references measure agreement with those annotations, not complete defect accuracy; flag downstream automation that treats noisy proxy scores as infallible ground truth.
  - **Complement offline with online product metrics:** Pair offline benchmark scores with real usage metrics (e.g., suggestion acceptance and code retention).

## 5. CI/CD vs. Online Monitoring & Cadence

- **Separate CI from production monitoring, then connect them:**
  - **CI evals (regression protection):** Small, curated, purpose-built dataset (~100+ examples covering core flows, past bugs, edge cases). Must be fast and affordable; strongly favor deterministic assertions over expensive LLM judges.
  - **Online monitoring (production discovery):** Asynchronous evaluation of sampled live traffic; reference-free judges are often necessary; **track confidence intervals** and trigger investigation when the lower bound crosses thresholds.
  - **Closed loop:** Feed newly discovered production failure modes back into the CI regression suite.
- **Three-axis run cadence:** Balance **(1) run & maintenance cost**, **(2) saturation** (if 100% pass, harden, slow cadence, or retire expensive checks), and **(3) business cost of failure**. Before building an eval for a hypothetical high-severity error, red-team to trigger it at least once.
- **What to flag:**
  - Slow, costly, high-variance LLM judges running on every commit over saturated checks.
  - Production monitoring reporting point estimates on small samples with no confidence intervals or alerting thresholds.
  - No feedback path from production/run failures back into regression cases, or CI/monitoring conflated into one heavyweight suite.

## 6. Guardrails vs. Evaluators

- **Guardrails (synchronous, inline):** Sit in the critical request/response path before output reaches the user. Must be fast (milliseconds), deterministic/simple/explainable (regex, schema/type checks, keyword/PII detectors, lightweight classifiers), targeted at clear high-impact failures, logged, versioned, and tuned for **very low false-positive rates** (blocking good outputs is a user-visible production bug).
- **Evaluators (asynchronous, offline/batch):** Run after responses are generated to measure nuanced/subjective quality and drive improvement loops without adding request latency.
- **Inline LLM judge caution:** Almost never place a slow, non-deterministic LLM judge synchronously in the user critical path unless latency budget and FPR/FNR asymmetry explicitly justify it (e.g., a cascade invoked only on borderline cases).
- **Off-the-shelf guardrails:** Never adopt third-party LLM guardrails blindly without inspecting and versioning their exact prompts and testing their FPR/FNR on domain data.

## 7. Reporting, Dashboards & Review Tooling

- **Narrative over passive dashboards:** Cookie-cutter metric dashboards dump interpretation onto stakeholders. Effective eval reporting combines drillable per-check pass rates, failure-mode trends, sample sizes/error counts, plausible root causes, and next steps.
- **Design for verification ("it's hard to eval" is a product smell):** Surface intermediate artifacts (such as extracted facts linked back to source clauses or retrieved documents) so domain experts can verify outputs step-by-step during normal review. When building evidence-extraction helpers for oversized traces, validate the extraction with a domain expert.
- **Custom minimal annotation tools:** When reviewing annotation/viewer code, prefer domain-native rendering (render emails as emails, code with syntax highlighting, diffs as diffs), full trace with collapsible technical details, progress indicators ("45 of 100"), keyboard shortcuts, filtering/search/clustering, and surfacing flagged traces first—while staying minimal.
- **Internal eval platforms:** Should standardize *process* (error analysis, sampling, human-label judge validation) and shared result storage—not force generic off-the-shelf metrics across unrelated products.
