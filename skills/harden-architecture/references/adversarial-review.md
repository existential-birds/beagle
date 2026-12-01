# Cold Adversarial Review

Every wave is reviewed by a reader with no attachment to the edits, whose job is to break the diff.

## Contents

1. Setup
2. Reviewer brief
3. Five lenses
4. Finding format
5. Triage and re-review

## 1. Setup

- **Fresh context.** If the agent supports subagents or fresh sessions, dispatch one. Otherwise run a separate pass that re-reads the diff from disk, and state in the report that the review was not independent.
- **Read-only.** The reviewer does not edit tracked files, commit, push, or write to any external system. It may run verification commands.
- **Inputs.** The worktree path, the base and head refs of the wave (the wave is committed before review), the list of invariants the wave claims, and the lenses below.
- **Withheld.** The author's reasoning, the decisions log, and any summary of why the change is correct. Give the reviewer claims to break, not arguments to accept.

## 2. Reviewer brief

Fill the placeholders and send verbatim:

```text
You are reviewing a diff you did not write. Your job is to break it, not to approve it.

Worktree: <absolute path>
Diff range: <base ref>..<head ref>
Claimed invariants:
- <invariant 1>
- <invariant 2>

Rules:
- Read-only. Do not edit tracked files, commit, or push. You may run tests, TLC, Lean, and linters.
- Do not read `.beagle/hardening/`. It holds the author's notes.
- Read every changed file in full, and the callers of every changed entry point.
- For each of the five lenses, either report findings or state what you checked and found sound.
- A finding needs a concrete break scenario: specific inputs, interleaving, or sequence, and the wrong outcome.
- Quote the code you are judging from a fresh read. Do not rely on file names or the diff summary.
- Report each finding as: [FILE:LINE] ISSUE_TITLE, then Lens, Scenario, Evidence, Suggested fix.

Lenses: <paste section 3>
```

## 3. Five lenses

**1. Concurrency, locking, and performance**

- Can any interleaving, retry, partial failure, or out-of-order event corrupt state, drop an update, or deadlock?
- Is every compare-and-swap followed by a rows-affected check, and can a status recur so that a stale holder's predicate still matches?
- Is any effect emitted before commit, or on a transition that did not happen?
- Did the change add a lock, a write, or an extra query to a hot read path?

**2. External boundaries, types, and clocks**

- What happens on an unknown enum value, `null`, a missing field, or mixed casing?
- Are numeric comparisons exact where the database is exact?
- What happens under clock skew, a timeout, or a 5xx with a non-JSON body?
- Does old code, an old client, or a queued payload still parse under the changed contract?

**3. UI stuck states and lifecycle**

- Can any combination of loading, error, cold reload, rapid retry, navigation, or a second tab leave the user with no exit?
- Can a stale response overwrite a later state?
- Is every timer, listener, and subscription torn down on reset and on unmount?
- Do two views of the same data ever disagree?

**4. Formal spec honesty**

- Are exported tables generated from production code, and does regenerating them produce no diff?
- Does each buggy config fail the way its header says (exit 12 naming the invariant, or exit 13 on its sole temporal property) rather than on a parse error, a config error, or the initial state? Does the fixed config check the same property?
- Does each TLA+ action match the lock and transaction granularity of the code it models?
- Is every proof file built, and are axioms asserted per theorem? Is any proof closed with `sorry`, an added axiom, or unrecorded native evaluation?
- Is the explored state space large enough to be meaningful?

**5. DRY, legibility, and restraint**

- Did complexity go down, or did it move?
- Does every added abstraction pass the deletion test?
- Are there added import cycles, leftover dead code, or half-migrated callers?
- Were concepts with different domain meaning merged because they looked alike?
- Does the change follow the repository's conventions?

## 4. Finding format

```markdown
## Review of <base>..<head>

### Findings

1. [src/jobs/claim.ts:42] Lost-race path still enqueues the job
   - Lens: Concurrency, locking, and performance
   - Scenario: Workers A and B both read `pending`. A wins the update. B's update affects 0 rows, but line 47 enqueues unconditionally, so the job runs twice.
   - Evidence: `await queue.add(job.id)` at line 47 is outside the `if (rows === 1)` block.
   - Suggested fix: Move the enqueue inside the rows-affected branch.

### Checked and sound

- External boundaries, types, and clocks: read `parseStatus` and its three callers; unknown values map to `unknown` and are handled.
- UI stuck states and lifecycle: no client code in this diff.

### Verification run

| Command | Result |
|---------|--------|
| <exact command> | <exact outcome> |
```

## 5. Triage and re-review

1. **Verify each finding** against the code before acting, following the `review-verification-protocol` skill ([../../review-verification-protocol/SKILL.md](../../review-verification-protocol/SKILL.md)). Reproduce the scenario with a test where possible.
2. **Classify** each as confirmed, rejected with a reason, or needs sign-off.
3. **Fix** every confirmed finding with a regression test or proof, and re-run the full verification.
4. **Re-review once**, limited to the fixes. The second pass verifies that flagged issues were resolved and does not open unrelated findings.
5. **Record** counts in the wave log: findings, confirmed, rejected, deferred.
