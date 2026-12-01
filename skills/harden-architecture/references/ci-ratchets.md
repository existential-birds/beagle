# CI Ratchets and Test Speed

A ratchet is a CI check whose violation set can only stay the same or shrink. Every architectural invariant a wave establishes gets one in the same wave.

## Contents

1. Ratchet mechanics
2. Standard ratchets
3. Model-sync check
4. Table and contract drift check
5. Test and CI speed rules

## 1. Ratchet mechanics

- **Fingerprints, not counts.** The detector prints a sorted list of violation fingerprints such as `path:rule:symbol`, one line per occurrence, and the comparison is line for line. Two violations in the same symbol are two lines, so a second one cannot hide behind the first. Leave line numbers out; they churn. A bare count lets a fresh violation hide behind an unrelated fix.
- **Committed baseline.** The baseline file lists the allowed fingerprints. CI fails on a fingerprint that is not in the baseline, and also on a baseline entry that no longer occurs. The second failure is what makes it a ratchet: the stale entry has to be removed, so the baseline shrinks with every fix.
- **Counts only as a fallback.** If only a count is feasible, fail whenever the count differs from the baseline in either direction.
- **The baseline never grows.** Adding an entry is a human sign-off item. Never grow a baseline to get a green build.
- **Moves rewrite entries one for one.** Moving or renaming a file changes the path in its fingerprints. Rewriting those entries is allowed when the total does not rise and the rewrite is listed in the wave record.
- **Prove the detector is live.** Seed one violation, watch the check fail locally, remove it, and record that in the wave record. A detector that has never failed has not been tested.
- **Suppressions are violations.** If an inline suppression exists, it requires a reason and is itself counted and ratcheted.
- **Reuse the linter.** Prefer a custom rule or boundary configuration in the repository's existing linter. A pattern script is acceptable when the pattern is syntactically reliable. Keep the check inside an existing lint command and under a few seconds. A check that needs a CI workflow change waits for sign-off and runs locally meanwhile.

## 2. Standard ratchets

| Ratchet | Flags | Notes |
|---------|-------|-------|
| `state-writes` | A status or state column written outside its owner module | Cover ORM setters, bulk updates, and raw SQL. Allowlist migrations and backfills with a reason each |
| `json-spreads` | Load, modify in memory, save on a JSON, array, or counter column with concurrent writers | The fix is one atomic statement |
| `cross-layer-imports` | Client or UI code importing database or server internals; business logic in transport layers; core modules importing I/O or SDK modules | Use the stack's import-boundary linter |
| `any-baseline` | Weak-type escape hatches for the stack, plus enum or error-code literals copied outside their canonical definition | Scope to hot paths first if the repository-wide count is large |
| `model-sync` | A modeled source changed without its formal spec changing | Section 3 |
| `tables-check` | Exported tables, generated clients, or generated constants differ from a fresh regeneration | Section 4 |

Use the repository's naming for these. The names above are conventions, not required script names.

## 3. Model-sync check

Each spec declares `Models: <comma-separated repository paths>`. For a long list, repeat the `Models:` token on every line: the check reads only lines that contain it, so a path wrapped onto a bare continuation line is not checked. A path may be a file or a directory. The check fails when any modeled path differs from the merge base and neither the spec nor one of its configs does.

- **Scoped, pinned waiver.** A trailer `Model-unchanged: <Module>: <reason>` waives the check for that module only, and only when it sits on the last commit that touches the modeled paths. A waiver on an earlier commit does not cover a later change.
- **Stale paths fail.** A `Models:` path that no longer exists fails the check, so renames force the header to be updated.
- **Working tree included.** The comparison is merge base against the working tree, so the check is meaningful before the wave is committed. Stage newly created files first, specs and sources alike, because untracked files are invisible to the diff. A waiver never covers uncommitted changes.
- **Run on pull requests with full history.** A shallow clone cannot compute the merge base. Squash merges can drop the trailer from default-branch history, so gate on the pull request and do not re-run the check after merge unless the squash message keeps trailers.

```bash
#!/usr/bin/env bash
# Fail when a path named in a spec's `Models:` header differs from BASE and the spec does not,
# unless the last commit touching those paths carries `Model-unchanged: <Module>: <reason>`.
set -uo pipefail
cd "$(git rev-parse --show-toplevel)" || exit 2
base="$(git merge-base "${1:?base ref, for example origin/main}" HEAD)" || exit 2
dir="${2:-specs}"
fail=0
for spec in "$dir"/*.tla; do
  [ -e "$spec" ] || { echo "FAIL no .tla files in $dir (the path is relative to the repository root)"; exit 1; }
  module="$(basename "$spec" .tla)"
  case "$module" in *_TTrace_*) continue ;; esac
  fixed="$dir/${module}_Fixed.cfg"
  buggy=("$dir/${module}"_Buggy_*.cfg)
  srcs=()
  while IFS= read -r src; do
    [ -n "$src" ] && srcs+=("$src")
  done < <(sed -n 's/^.*Models:[[:space:]]*//p' "$spec" | tr ',' '\n' | sed -E 's/^[[:space:]]+|[[:space:]]+$//g')
  if [ "${#srcs[@]}" -eq 0 ]; then
    if [ -e "$fixed" ] || [ -e "${buggy[0]}" ]; then
      echo "FAIL $spec: missing 'Models: <paths>' header"; fail=1
    fi
    continue # no header and no configs: helper module
  fi
  missing=0
  for src in "${srcs[@]}"; do
    [ -e "$src" ] || { echo "FAIL $spec: modeled path '$src' does not exist"; fail=1; missing=1; }
  done
  [ "$missing" -eq 0 ] || continue
  git diff --quiet "$base" -- "${srcs[@]}" && continue          # modeled sources unchanged
  git diff --quiet "$base" -- "$spec" "$fixed" "${buggy[@]}" || continue # spec or a config changed too
  git diff --quiet HEAD -- "${srcs[@]}" && # a waiver never covers uncommitted changes
    git log -1 --format=%B "$base"..HEAD -- "${srcs[@]}" | grep -q "^Model-unchanged: ${module}: ." && continue
  echo "FAIL $spec: modeled sources changed but the spec did not; update it, or add a 'Model-unchanged: ${module}: <reason>' trailer to the last commit that touches them"
  fail=1
done
exit "$fail"
```

The spec directory argument is relative to the repository root. Touching a spec satisfies the check mechanically; whether the edit reflects the source change is a review question.

## 4. Table and contract drift check

1. Run every generator: exported state tables, API clients, enum constants.
2. Require `git status --porcelain -- <generated paths>` to print nothing. Unlike `git diff --exit-code`, this also catches a generated file that was never committed.
3. Fail with the generator command in the message so the fix is one copy-paste.

Generators must be deterministic for this to work: sorted output, no timestamps, no environment reads.

## 5. Test and CI speed rules

- **Measure first.** Record the slowest tests, the slowest jobs, and total wall-clock before and after. Report both numbers.
- **Fake time.** Replace real sleeps in unit tests with fake timers or an injected clock.
- **Shard only order-independent suites.** Run the suite in random order first and fix shared state. Then shard, balanced by recorded file duration where the runner supports it.
- **Cache** dependency installs, build and transform outputs, and formal toolchains, keyed on lockfile and toolchain hashes.
- **Remove duplicate passes.** Run lint and typecheck once and feed their machine-readable output to every consumer, ratchets included.
- **Coverage.** When the default branch already runs coverage, drop the duplicate pull-request coverage run only if no pull-request gate depends on it (threshold, diff coverage, or a required status). Otherwise keep it.
- **Never buy speed with safety.** Do not delete or skip tests, lower thresholds, or retry until green. Quarantining a flaky test is a sign-off item.
- **CI workflow edits are a sign-off class.** Put them on their own branch and pull request with before and after timings.
