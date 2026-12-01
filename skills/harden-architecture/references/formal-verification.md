# Formal Verification: TLA+ and Lean 4

Rules, worked examples, and CI wiring. Apply formal methods only where subtle bugs corrupt data, break concurrency invariants, or trap users, and always wire them to production code.

## Contents

1. What each tool can claim
2. TLA+ rules
3. TLC exit codes
4. TLA+ worked example
5. TLC CI runner
6. Lean 4 rules
7. Lean 4 worked example
8. Pinning and caching toolchains
9. What to report

## 1. What each tool can claim

- **TLC checks a model, within bounds.** A passing run says the model satisfies its invariants for the constants in the config (for example three workers and one job). It is not a proof for all sizes and not a proof about the code. The link to code is the `Models:` header, the model-sync check, and, wherever a test can reproduce the interleaving, an implementation test for each buggy trace.
- **A Lean `decide` proof covers the exported table.** It says nothing about code that does not read that table, and it is only as trustworthy as the exporter.
- **Neither replaces tests** of runtime wiring, I/O, and error shapes.

State these limits in the report. Do not write "proven correct" for a bounded model check.

## 2. TLA+ rules

Use TLA+ for interleavings too numerous to enumerate against real code: concurrent writes to shared records, counters, balances, quotas, or rankings; duplicate or out-of-order events racing local writes or workers; job leases, expiry and rollover transitions, idempotent retries, concurrent claims; multi-tab, multi-device, and offline or reconnect recovery.

1. **Atomicity mirrors production.** One TLA+ action per step that production executes atomically. A check-then-act sequence is two actions unless a lock, a unique constraint, or a single conditional statement serializes it. Write each narrowing assumption in the header: isolation level, lock held, constraint relied on.
2. **Naming.** `<Module>.tla`, `<Module>_Fixed.cfg`, and one or more `<Module>_Buggy_<slug>.cfg`. One module serves both through a constant switch or an alternate next-state relation, so fixed and buggy share every definition except the fix. A module with no configs and no `Models:` header is a helper and is skipped by the checks.
3. **Header.** Each spec declares `Models: <comma-separated repository paths>`, its bounds, its atomicity assumptions, and its fairness assumptions.
4. **Every spec has a negative config.** Each buggy config starts with exactly one `\* Expect-violation: <Name>` line and a `\* Guards: <regression test path, or the bug or failure mode when no test can reproduce it>` line. A spec with only passing configs can be vacuously true.
5. **A negative config passes CI only by failing correctly.** CI asserts that TLC exits 12 and reports `Invariant <Name> is violated.`, or exits 13 when `<Name>` is the config's only temporal property. A parse error, a config error, a deadlock, a different invariant, or an invariant already false in the initial state is a broken negative test, not a pass.
6. **Fixed and buggy are paired.** The fixed config checks every invariant and property that a buggy config names. Otherwise the fix is unproven.
7. **Check for vacuity.** Include a type invariant. Report distinct states and depth: a handful of states for a multi-actor protocol means the model cannot move. Read the buggy trace and confirm it is the intended interleaving.
8. **Keep deadlock checking on.** TLC reports a deadlock when no action is enabled. Model legitimate termination as an explicit stuttering action. The `-deadlock` flag and `CHECK_DEADLOCK FALSE` in a config both disable the check, and stuck states are exactly what recovery specs exist to find.
9. **Liveness needs fairness.** "Eventually leaves loading" holds only under a fairness assumption in the specification formula. Say which actions are fair and what in production guarantees it (a retry loop, a timeout). Without fairness every liveness property fails by stuttering; with fairness that production does not provide, it passes vacuously. Do not combine symmetry sets with liveness properties.
10. **Small bounds.** Two or three actors and one or two resources expose most interleaving bugs. When the state space explodes, cut data detail before cutting interleavings.
11. **Ignore trace artifacts.** Some TLC versions write `<Module>_TTrace_<timestamp>.tla` and `.bin` files beside the spec on every violation. Add `*_TTrace_*` to the ignore file.

## 3. TLC exit codes

| Exit | Meaning | Acceptable for |
|------|---------|----------------|
| 0 | No error found | Fixed configs |
| 11 | Deadlock reached | Nothing |
| 12 | Safety invariant violated | Buggy configs, when the output names the expected invariant |
| 13 | Temporal or action property violated | Buggy configs whose only property is the expected one |
| 150 | Parse or semantic error in the spec | Nothing |
| 151 | Config error, such as an unknown invariant name | Nothing |
| 255 | Other error, such as a missing or malformed config file | Nothing |

## 4. TLA+ worked example

Workers race to claim one job. The read and the write are separate actions because production issues them as separate statements.

```tla
----------------------------- MODULE JobClaim -----------------------------
\* Models: src/jobs/claim.ts, src/jobs/transitions.ts
\* Bounds: one job, the Workers set from the config.
\* Atomicity: the status read and the status write are separate steps because production
\* issues them as separate statements. Each single UPDATE is one atomic step.
\* Fairness: WF_vars(Next), justified by the worker poll loop, which retries until it reads
\* a status other than pending.
EXTENDS Naturals, FiniteSets
CONSTANTS Workers, UseCAS
VARIABLES status, seen, claimed

vars == <<status, seen, claimed>>

TypeOK == /\ status \in {"pending", "claimed"}
          /\ seen \in [Workers -> {"unread", "pending", "claimed", "done"}]
          /\ claimed \subseteq Workers

Init == /\ status = "pending"
        /\ seen = [w \in Workers |-> "unread"]
        /\ claimed = {}

Read(w) == /\ seen[w] = "unread"
           /\ seen' = [seen EXCEPT ![w] = status]
           /\ UNCHANGED <<status, claimed>>

\* UseCAS = TRUE models `UPDATE ... WHERE status = 'pending'` plus a rows-affected check.
\* UseCAS = FALSE models the unconditional write issued after a stale read.
Write(w) == /\ seen[w] = "pending"
            /\ seen' = [seen EXCEPT ![w] = "done"]
            /\ IF UseCAS /\ status # "pending"
                 THEN UNCHANGED <<status, claimed>>
                 ELSE /\ status' = "claimed"
                      /\ claimed' = claimed \cup {w}

GiveUp(w) == /\ seen[w] = "claimed"
             /\ seen' = [seen EXCEPT ![w] = "done"]
             /\ UNCHANGED <<status, claimed>>

Finished == /\ \A w \in Workers : seen[w] = "done"
            /\ UNCHANGED vars

Next == \/ \E w \in Workers : Read(w) \/ Write(w) \/ GiveUp(w)
        \/ Finished

Spec == Init /\ [][Next]_vars /\ WF_vars(Next)

AtMostOneClaim == Cardinality(claimed) <= 1
EventuallyClaimed == <>(status = "claimed")
=============================================================================
```

`JobClaim_Fixed.cfg`:

```text
SPECIFICATION Spec
CONSTANTS
  Workers = {w1, w2, w3}
  UseCAS = TRUE
INVARIANTS TypeOK AtMostOneClaim
PROPERTY EventuallyClaimed
```

`JobClaim_Buggy_NoCAS.cfg`, a safety negative:

```text
\* Expect-violation: AtMostOneClaim
\* Guards: tests/jobs/claim.race.test.ts (double-claim race)
SPECIFICATION Spec
CONSTANTS
  Workers = {w1, w2}
  UseCAS = FALSE
INVARIANTS TypeOK AtMostOneClaim
```

`JobClaim_Buggy_NoFairness.cfg`, a liveness negative that drops the fairness assumption:

```text
\* Expect-violation: EventuallyClaimed
\* Guards: a worker loop with no retry timer can stall forever (failure mode)
INIT Init
NEXT Next
CONSTANTS
  Workers = {w1, w2}
  UseCAS = TRUE
PROPERTY EventuallyClaimed
```

Expected results:

- Fixed: exit 0, 56 distinct states, depth 7.
- `NoCAS`: exit 12, `Error: Invariant AtMostOneClaim is violated.`, and a five-state trace in which both workers read `pending` before either writes.
- `NoFairness`: exit 13, `Error: Temporal properties were violated.`, with a stuttering counterexample.

## 5. TLC CI runner

Adapt to the repository's task runner and keep the assertions. Write each config's `PROPERTY` on one line so the runner can read it.

```bash
#!/usr/bin/env bash
# Every <Module>_Fixed.cfg must pass. Every <Module>_Buggy_<slug>.cfg must fail the way its header says.
set -uo pipefail
jar="${TLA_JAR:?path to the checksum-verified tla2tools.jar}"
dir="${1:-specs}"
fail=0
bad() { echo "FAIL $*"; fail=1; }
for spec in "$dir"/*.tla; do
  [ -e "$spec" ] || { echo "FAIL no .tla files in $dir"; exit 1; }
  module="$(basename "$spec" .tla)"
  case "$module" in *_TTrace_*) continue ;; esac # trace specs that some TLC versions write beside the module
  fixed="$dir/${module}_Fixed.cfg"
  buggy=("$dir/${module}"_Buggy_*.cfg)
  [ -e "${buggy[0]}" ] || buggy=()
  if [ ! -e "$fixed" ] && [ "${#buggy[@]}" -eq 0 ] && ! grep -q 'Models:' "$spec"; then
    continue # helper module: no configs and no Models header
  fi
  if [ ! -e "$fixed" ] || [ "${#buggy[@]}" -eq 0 ]; then
    bad "$module: needs ${module}_Fixed.cfg and at least one ${module}_Buggy_<slug>.cfg"
  fi
  for cfg in "$fixed" ${buggy[@]+"${buggy[@]}"}; do
    [ -e "$cfg" ] || continue
    tr -s '[:space:]' ' ' <"$cfg" | grep -q 'CHECK_DEADLOCK FALSE' && { bad "$cfg: deadlock checking is disabled"; continue; }
    out="$(java -cp "$jar" tlc2.TLC -metadir "$(mktemp -d)" -config "$cfg" "$spec" 2>&1)"
    code=$?
    states="$(grep -Eo '[0-9]+ distinct states found' <<<"$out" | tail -1)"
    if [ "$cfg" = "$fixed" ]; then
      [ "$code" -eq 0 ] || { bad "$cfg: wanted exit 0, got exit $code"; continue; }
    else
      grep -q '^\\\* Guards: .' "$cfg" || bad "$cfg: missing '\\* Guards: <test, bug, or failure mode>' header"
      [ "$(grep -c '^\\\* Expect-violation: ' "$cfg")" -eq 1 ] ||
        { bad "$cfg: needs exactly one '\\* Expect-violation: <Name>' header"; continue; }
      want="$(sed -n 's/^\\\* Expect-violation: *//p' "$cfg")"
      sed -e 's/\\\*.*//' -e 's/(\*.*\*)//g' "$fixed" 2>/dev/null | grep -qw -- "$want" ||
        { bad "$cfg: $fixed does not check $want, so the fix is unproven"; continue; }
      ok=0
      [ "$code" -eq 12 ] && grep -qF "Invariant $want is violated." <<<"$out" && ok=1
      [ "$code" -eq 13 ] && [ "$(grep -cE '^PROPERT(Y|IES) ' "$cfg")" -eq 1 ] &&
        grep -qxE "PROPERT(Y|IES) +$want" "$cfg" && ok=1
      [ "$ok" -eq 1 ] ||
        { bad "$cfg: wanted $want violated (exit 12 for an invariant, exit 13 for a sole temporal property), got exit $code"; continue; }
    fi
    echo "ok   $cfg (exit $code, ${states:-no states reported})"
  done
done
exit "$fail"
```

The runner cannot judge whether a model is honest. Atomicity, bounds, and whether the trace is the intended one remain review questions.

## 6. Lean 4 rules

Use Lean for universal properties over finite tables: exhaustiveness and totality of decision, eligibility, or routing matrices; disjoint and complete status partitions; soundness and precedence of external-to-internal status mappings; transition-table invariants such as "terminal states have no outgoing edges" and monotonic progression; and comparator laws over a finite domain. For a three-way comparator: `cmp a b` and `cmp b a` have opposite signs; it is transitive; and when `cmp a b` is equal, `cmp a c` and `cmp b c` have the same sign for every `c`. For a `less` relation: irreflexive, asymmetric, transitive, with transitive incomparability.

1. **Tables are generated from production.** The exporter imports the production module and either serializes the literal table the code reads at runtime or evaluates the production decision function over its entire finite input domain. It never parses source text, and nobody transcribes by hand. If the logic is an `if` or `switch` ladder, export by evaluation, or make it table-driven first.
2. **The exporter is trusted code.** Keep it small and deterministic, and test that exported cardinalities equal the production enum's. The generated file names its generator and source in a header. CI regenerates it and fails on any difference.
3. **Prove the list covers the type** (`statuses_complete` below), so quantifying over the list equals quantifying over the type. This cannot detect a status the exporter dropped from both the type and the lists. Only the cardinality test in rule 2 does.
4. **Keep table names out of the status namespace.** A production status named `active` or `all` would collide with a list of the same name declared inside the type's namespace.
5. **Start with `decide`.** On large tables it stops with `maximum recursion depth has been reached`. Use `decide +kernel`, or raise `maxRecDepth` for that theorem. `native_decide` and `decide +native` add a per-theorem axiom that trusts the compiler. Use them only as a last resort: the axiom must appear in that theorem's guard (rule 7) and in the decisions log as a sign-off item.
6. **Build every proof file.** A Lake library builds only the modules reachable from its root unless `globs` says otherwise, so an unimported file with a false theorem is silently skipped. Set `globs` to cover all submodules.
7. **Assert axioms, do not just print them.** A theorem closed with `sorry` only warns and the build exits 0. Build with `lake build --wfail`, and guard each theorem's `#print axioms` output with `#guard_msgs`. Then `sorry`, a declared `axiom`, `native_decide`, and `decide +native` each change a guarded line and fail the build until someone edits the guard on purpose. A text search for `native_decide` misses `decide +native`.
8. **Run a negative check.** Mutate the production table locally, regenerate, and confirm the build fails on the intended theorem. Then revert.
9. **Core Lean only**, unless the repository already depends on a library. A large dependency turns a one-second check into a slow CI job.
10. **Skip Lean when a test suffices.** For a small finite domain, an exhaustive enumeration test in the repository's language gives the same guarantee without a second toolchain.

Replace a hand-copied brute-force table test only when a proof over the exported production table fully supersedes it. Keep tests that exercise runtime wiring, I/O, or error shapes.

## 7. Lean 4 worked example

`lakefile.toml`:

```toml
name = "formal"
defaultTargets = ["Formal"]

[[lean_lib]]
name = "Formal"
globs = ["Formal.+"]
```

`Formal/Generated.lean`, written by the exporter:

```lean
-- GENERATED by `export-state-tables` from src/orders/transitions.ts. DO NOT EDIT.
inductive Status where
  | pending | paid | shipped | cancelled
  deriving DecidableEq, Repr

namespace Tables
def statuses : List Status := [.pending, .paid, .shipped, .cancelled]
def terminal : List Status := [.shipped, .cancelled]
def active : List Status := [.pending, .paid]
def transitions : List (Status × Status) :=
  [(.pending, .paid), (.pending, .cancelled), (.paid, .shipped), (.paid, .cancelled)]
end Tables
```

`Formal/Theorems.lean`, written by hand:

```lean
import Formal.Generated
open Tables

/-- The exported list covers the exported type, once each. -/
theorem statuses_complete : ∀ s : Status, s ∈ statuses := by
  intro s; cases s <;> decide
theorem statuses_nodup : statuses.Nodup := by decide

/-- `terminal` and `active` partition the statuses. -/
theorem partition_covers : ∀ s ∈ statuses, s ∈ terminal ∨ s ∈ active := by decide
theorem partition_disjoint : ∀ s ∈ terminal, s ∉ active := by decide

/-- Terminal statuses have no outgoing edge; every active status has one. -/
theorem terminal_is_final : ∀ e ∈ transitions, e.1 ∉ terminal := by decide
theorem active_not_stuck : ∀ s ∈ active, ∃ e ∈ transitions, e.1 = s := by decide
```

`Formal/Audit.lean`, one guard per theorem:

```lean
import Formal.Theorems

/-- info: 'statuses_complete' depends on axioms: [propext] -/
#guard_msgs in #print axioms statuses_complete
/-- info: 'statuses_nodup' does not depend on any axioms -/
#guard_msgs in #print axioms statuses_nodup
/-- info: 'partition_covers' depends on axioms: [propext] -/
#guard_msgs in #print axioms partition_covers
/-- info: 'partition_disjoint' depends on axioms: [propext] -/
#guard_msgs in #print axioms partition_disjoint
/-- info: 'terminal_is_final' depends on axioms: [propext] -/
#guard_msgs in #print axioms terminal_is_final
/-- info: 'active_not_stuck' does not depend on any axioms -/
#guard_msgs in #print axioms active_not_stuck
```

`lake build --wfail` succeeds. Each of these fails it: a false theorem (`decide` reports that it `proved that the proposition ... is false`), a `sorry` (the guard sees `sorryAx`), `decide +native` (the guard sees an added axiom), and a false theorem in a file nothing imports (the glob still builds it). Fill each guard from the actual output. No axioms or `propext` needs no sign-off. Any other axiom in a guard is a sign-off item.

## 8. Pinning and caching toolchains

- **TLC.** Download `tla2tools.jar` from a stable tagged release, not a rolling or pre-release build whose artifact can be republished under the same tag. Commit its SHA-256 and verify it after every download and every cache restore. Key the cache on that hash. Pin the Java major version.
- **Lean.** The `lean-toolchain` file pins the compiler. Commit `lake-manifest.json`. Cache the toolchain directory and `.lake` keyed on the hash of those two files.
- With warm caches both checks finish in seconds, so run them on every pull request and do not hide them behind path filters that can skip a required check.

## 9. What to report

- Per TLC config: exit code, distinct states, depth, and the bounds used.
- Per Lean build: theorem count, the guarded axiom lines, and that `--wfail` was used.
- The exact commands, and anything that was not run.
