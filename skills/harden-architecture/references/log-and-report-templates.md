# Log and Report Templates

Working files live in `.beagle/hardening/<slug>/` inside the worktree, separate from application code. Commit them only when the repository already tracks `.beagle/` or the user asks. Their content must survive worktree removal: carry the decisions log into the pull request description, or into the final report when there is no pull request. Never run `git clean` in the worktree.

## Contents

1. Architecture map
2. Decisions and risks log
3. Wave record
4. Pull request description

## 1. Architecture map

`.beagle/hardening/<slug>/architecture-map.md`. Keep it compact: paths and one-line notes, not prose.

```markdown
# Architecture Map: <repo> @ <commit>

## 1. Subsystems by liveness
| Subsystem | Live? | Evidence | User impact |
|-----------|-------|----------|-------------|
| checkout | live | route `/checkout`, flag `checkout_v2` on by default | high |
| legacy-export | unknown | no route; cron entry in `infra/cron.yaml` | ask |

## 2. Persisted state columns and writers
| Column | Owner today | Every writer (file:line) |
|--------|-------------|--------------------------|

## 3. Duplicated flows and coupled-boolean ladders
| Pattern | Copies | Files |
|---------|--------|-------|

## 4. Server concurrency and data-integrity hotspots
Missing compare-and-swap or locks on writes, non-atomic JSON updates, read-after-write
replica hazards, unbounded queries, cache stampedes, time zone and clock skew.

## 5. Client lifecycle and stuck-UI hotspots
Missing generation guards, uncancelled timers or listeners, double-submit races, errors
hidden behind loading flags.

## 6. Test and CI bottlenecks
Slow tests, real sleeps, missing sharding, duplicate lint or build passes, weak-typing hotspots.

## Ranked backlog
| Rank | Target | Phase | Impact (high, medium, low) | Risk class | Lock planned |
|------|--------|-------|----------------------------|------------|--------------|
```

## 2. Decisions and risks log

`.beagle/hardening/<slug>/decisions-and-risks.md`. Three buckets, appended per wave.

```markdown
# Decisions and Risks

## 1. Confirmed bugs fixed
| Wave | Bug | Root cause | Regression test or proof |
|------|-----|------------|--------------------------|

## 2. Structural cleanups (behavior-preserving)
| Wave | Change | Callers migrated | Old path deleted |
|------|--------|------------------|------------------|

## 3. Needs human sign-off
| Wave | Item | Why ambiguous or high risk | Where it lives |
|------|------|----------------------------|----------------|

Bucket 3 holds ambiguous product behavior, deferred items, sign-off classes (authentication,
billing, data deletion, CI workflows, production migrations, public contracts), added
toolchains, baseline additions, quarantined tests, parked waves, and any proof that depends on
an axiom other than `propext` (`native_decide`, `decide +native`, or a declared axiom).
```

## 3. Wave record

Append one per wave to the decisions log.

```markdown
## Wave <n>: <target>

- Owner module: <path>
- Invariant established: <one sentence>
- Liveness evidence: <search pattern and result>
- Characterization tests: <files>, <count>, verified failing against <deliberate break>
- Callers migrated: <count>. Old entry point search: `<pattern>` returned 0 hits
- Compatibility readers kept: <path and removal condition, or "none">
- Lock: <ratchet name and baseline> | <property tests> | <TLC configs> | <theorems> | <pending sign-off>
- Negative check: <what was seeded and how it failed>

| Command | Result | Wall-clock |
|---------|--------|------------|
| <exact command> | <exact counts> | <seconds> |

- Review: <independent or not independent>. Findings <n>, confirmed <n>, rejected <n>, deferred <n>
- Not run: <check and reason, or "none">
- Commit: <sha> <subject>
```

## 4. Pull request description

Open one pull request per branch: behavior-preserving structure, confirmed bug fixes, and each sign-off class on its own. Follow the repository's pull request template when it has one, and include these sections.

```markdown
## Architecture summary
<What had several owners or copies before, and what owns it after. Three to six sentences.>

## Metrics
| Metric | Before | After |
|--------|--------|-------|
| Production lines | | |
| Test, spec, and generated lines | | |
| Ratchet baselines (<name>) | | |
| Test wall-clock | | |
| CI wall-clock | | |

## Decisions log
- Confirmed bugs fixed: <each with root cause and regression test or proof, or "none">
- Structural cleanups (behavior-preserving): <each with callers migrated and old path deleted, or "none">
- Needs sign-off: <each with why and where it lives, or "none">

## Deploy order
<Expand, migrate, contract steps. Which versions must coexist. "No ordering constraint" if none.>

## Risks
<What could go wrong, how it would show up, how to roll back.>

## Verification
| Command | Result |
|---------|--------|
| <exact command> | <exact counts> |

Formal checks: <per TLC config: exit code, distinct states, bounds> | <Lean: theorems, axioms output>
Adversarial review: <independent or not>. <findings, confirmed, fixed>
Not run: <check and reason, or "none">
```
