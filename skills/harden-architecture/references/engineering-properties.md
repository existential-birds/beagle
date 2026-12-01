# Engineering Properties

Detection steps, remedies, and traps for the eight properties. Stack-specific names are examples; use whatever the repository already uses.

## Contents

1. Explicit state machines, single owners, stronger typing
2. Functional core, imperative shell
3. DRY through shared primitives
4. One source of truth
5. Deep modules and locality of change
6. Concurrency, races, and lifecycles
7. Enforceable architecture
8. Evidence over confidence
9. Per-stack mapping
10. Compatibility constraints

## 1. Explicit state machines, single owners, stronger typing

**Rule.** Every persisted status column and every multi-step client or async flow has one owner module holding its transition table or a total pure reducer. Nothing else writes that status. Coupled booleans (`isLoading` + `isErrored`, `solved` + `lost`, `hasSubmitted` + `busy`) become one closed state type. Matches over it are exhaustive with no wildcard arm, so adding a state breaks every consumer at type-check time.

**Find it.**

- Search for every write to each status column: ORM setters, bulk updates, raw SQL strings, migrations, backfills, admin scripts, database triggers.
- Look for groups of n booleans where fewer than 2^n combinations are legal.
- Look for `if` ladders over the same fields repeated across files.

**Fix it.**

- Write `transition(state, event)` as a total function: every pair returns a next state or an explicit rejection value.
- Expose intent-named operations (`markPaid`, `cancel`) from the owner, not a generic `setStatus`.
- Persist through compare-and-swap (property 6).
- Replace weak types and stringly-typed boundaries on hot paths with real types. Section 9 lists each stack's escape hatches.

**Traps.**

- Static types stop at the process boundary. Parse database rows, network payloads, storage, and queue messages into the closed type at the edge, with an explicit branch for unknown values: a newer deploy may have added a member, and old rows may hold retired ones.
- Dynamically typed stacks cannot make states unrepresentable at compile time. Use the strictest checker mode available, a runtime exhaustiveness assertion, and property tests.
- Back the owner with a database constraint where it is cheap: an enum or check constraint, or a partial unique index for "at most one active X". A constraint is a schema migration and therefore a sign-off item.
- Migrations, backfills, and admin tools are legitimate non-owner writers. Allowlist each one in the linter with a reason.
- Removing or renaming a persisted state needs a data migration and a compatibility window (section 10).

## 2. Functional core, imperative shell

**Rule.** State transitions, rules, planners, scoring and eligibility matrices, recovery logic, and codecs are pure: no I/O, no SDK imports, no ambient inputs. The shell reads inputs, calls the core, and performs effects.

**Find it.**

- Core modules that import database, HTTP, or vendor SDK clients.
- Functions that read the clock, a random source, environment variables, locale, time zone, feature flags, or a global singleton internally.
- Handlers with business branching between I/O calls.

**Fix it.**

- Pass time, randomness, configuration, and flag values as arguments.
- Have the core return a decision or a description of effects as plain data. The shell executes it.

**Traps.**

- A catch-all context object passed everywhere is hidden coupling, not purity.
- A handler that still contains business `if` statements means logic leaked back into the shell.
- A function that mutates its arguments is not pure.
- Returning a small decision value is enough. Do not build an effect-interpreter framework.

## 3. DRY through shared primitives

**Rule.** When sibling features, routes, or screens repeat the same async loader, lifecycle, persistence, retry, or state-machine boilerplate, lift one typed primitive instead of patching each copy. Every migration is a closed loop: build the primitive, migrate all callers, delete the old path.

**The deletion test.** For every abstraction, wrapper, barrel file, flag, and compatibility layer ask: *if this layer were deleted, would complexity disappear, or would it spread to callers?* Keep only layers where it would spread, or that serve verified live callers or contracts.

**Find it.**

- Near-identical blocks across routes or screens.
- Fix commits that applied the same patch to several files (co-change in `git log`).
- Wrappers that only forward, flags that are always on or always off, shims with no remaining old callers.

**Fix it.** Prefer a primitive the framework or repository already provides (data-fetching layer, query cache, job framework) before writing one.

**Traps.**

- Duplication means the same knowledge, not similar-looking text. Lift only when the copies share semantics and change together: three or more call sites, or two with co-change history.
- A primitive that grows a mode flag per caller is the wrong abstraction. Split it or inline it.
- Report production lines separately from tests, specs, and generated files. Net-negative production lines are a signal, not a goal.

## 4. One source of truth

**Rule.** Every enum, error code, transition table, cap constant, and API contract lives in one canonical place. Downstream artifacts are generated from it: schema to client types and enum constants, production tables to formal-model constants. CI fails on drift.

**Find it.**

- The same literal set in server, client, and tests.
- Error-code strings compared in more than one layer.
- Exported constants computed from the environment at import time.

**Fix it.**

- Choose one generation direction per artifact: schema to types, or code to schema, never both.
- Generated files carry a header naming the generator command and saying not to edit.
- Generators are deterministic: sorted output, no timestamps, no environment reads.
- The drift check regenerates and requires `git status --porcelain` over the generated paths to print nothing, which also catches a generated file that was never committed.
- Export pure defaults separately from runtime overrides: a `DEFAULT_CAP` constant and a `resolveCap(env)` function.

**Traps.**

- A generated file is committed but the generator never runs in CI.
- A test imports the generated constant and asserts it equals itself.

## 5. Deep modules and locality of change

**Rule.** Small, well-named interfaces hide real complexity. Changing one domain rule touches one logical module, not copies across server, client, workers, and tests. Readable, obvious code beats clever indirection.

**Find it.**

- For the last several rule changes in `git log`, count the files each touched.
- Run the stack's import-cycle detector.
- Search for module-level mutable state and for functions whose result depends on call order.

**Fix it.**

- Move the rule into its owner.
- Break a cycle by extracting the shared type or contract downward, not with lazy imports.
- Replace module-level state with explicit parameters or owned instances.

**Traps.**

- Shallow service, manager, or helper layers add names and hide nothing.
- Splitting by technical kind (all types in one place, all utilities in another) reduces locality.
- A rename or move that does not reduce complexity is churn. Skip it.

## 6. Concurrency, races, and lifecycles

### Server

- **Compare-and-swap every state write.** `UPDATE ... SET status = :next WHERE id = :id AND status IN (:allowed_from)`, then branch on rows affected. A compare-and-swap whose row count is ignored is an unconditional write.
- **A status that can recur needs a token.** When a status can be entered more than once (leases, retries, requeues), a stale holder's predicate still matches. Add a version column, or a fencing token such as lease owner plus epoch, to the `WHERE` clause.
- **Zero rows is not always a lost race.** Reload and classify: the row is missing; the row is already in the target state from this same operation (idempotent success, emit nothing); anything else is an explicit conflict or rejection, never a silent success.
- **Know the isolation level.** In PostgreSQL at read committed, a conditional single-row update re-checks its predicate after waiting for a concurrent writer. At repeatable read or serializable the loser receives a serialization failure and the whole transaction needs a bounded retry. Other engines differ; read their documentation before modeling or fixing.
- **No read-modify-write on shared columns.** Counters, JSON, and arrays change in one statement (`SET n = n + 1`, `SET meta = COALESCE(meta, '{}'::jsonb) || :patch`). PostgreSQL specifics: without the `COALESCE` a NULL column stays NULL while reporting one row updated; `||` merges only the top level; `jsonb_set` does nothing when a parent key on the path is missing and returns NULL when the new value is SQL NULL.
- **Idempotency keys** are scoped to caller and operation, enforced by a unique constraint, and stored with the outcome so a duplicate returns the original result. Decide what a concurrent in-flight duplicate receives. A key covers retries of one intent. Two tabs or devices mint different keys, so duplicates across them need a business constraint: the state compare-and-swap, a unique natural key, or a key derived from the entity and its version.
- **Locks on write paths only.** Hot reads stay lock-free and write-free. Take multiple locks in a fixed order. Never hold a lock or open transaction across a network call. Prefer transaction-scoped advisory locks; session-scoped ones leak through connection poolers.
- **Single-flight on cold caches** deduplicates inside one process. With N instances the load still runs N times, so bound it or use a shared lock when the load is expensive. Never cache the failure, and deliver the error to every waiter.
- **Side effects** (events, emails, notifications) are gated on the actual transition (the compare-and-swap won) and emitted after commit. An in-process after-commit hook loses the effect when the process dies between commit and emit. That is acceptable for best-effort effects. Must-deliver effects go in an outbox row written in the same transaction and delivered at least once to idempotent consumers.
- **Read your own writes** from the primary or from the statement's returned row. Do not re-read from a replica that may lag.
- **Time and numbers.** Use the database clock for persisted comparisons such as expiry and leases, a monotonic clock for durations, and never compare wall clocks from two machines. In PostgreSQL `now()` is the transaction start time, so a long transaction needs `clock_timestamp()`. Compare money and quantities in exact numeric types, not floats.

### Clients

- **Stale responses.** Each async request captures a monotonic generation token and applies its result only when the token is still the newest and the owning scope is alive. Also cancel the request. Cancellation saves work, the token guarantees correctness, and both are needed because a response that already resolved is still delivered after cancellation.
- **Use the existing data layer** (framework loader, query cache library) when it already provides this, instead of a hand-rolled guard.
- **Teardown.** Every timer, listener, and subscription has a matching teardown on reset and on scope disposal or unmount.
- **Double submit.** Guard in the UI for experience. Correctness comes from the server: an idempotency key covers retries of the same intent, and a business constraint covers a second tab or device.
- **Loading never masks.** One status union holds loading, error, empty, offline, and ready. Every loading state has a bounded exit: success, error, timeout, or cancel.

## 7. Enforceable architecture

Each invariant established under properties 1 through 6 gets a mechanical check in the same wave, with a violation set that can only stay the same or shrink. Mechanics, the standard ratchet set, and the model-sync check are in the CI ratchets reference listed in `SKILL.md`.

## 8. Evidence over confidence

- **Characterize before changing.** Capture observable behavior as it is, including behavior that looks wrong. If a pinned behavior is a confirmed bug, fix it in its own commit, flip that assertion, add a regression test, and log it as a confirmed bug. If it is ambiguous, preserve it and log it for sign-off.
- **Verify before deleting.** Check static references; dynamic imports, reflection, string-keyed registries, and dependency-injection containers; routes, templates, scheduler and queue registrations; configuration and infrastructure manifests; feature-flag definitions; public package exports; persisted rows that still hold the value; and consumers outside the repository such as other services, older mobile clients, webhooks, and partner integrations.
- **Name what the repository cannot show.** Flag state held in a flag service, production traffic, and external consumers are not visible in code. Ask, or record the item as unknown. Unknown liveness counts as live for deletion and as lower priority for investment.
- **Rank evidence.** Recorded production signal outranks flag and route configuration, which outranks code references, which outranks names and comments.

## 9. Per-stack mapping

| Stack | Closed state type and exhaustiveness | Escape hatches to ratchet | Property testing | Deterministic time |
|-------|--------------------------------------|---------------------------|------------------|--------------------|
| TypeScript | Discriminated union, `switch` with a `never` check in `default` | `any`, `as` casts, non-null `!`, `@ts-ignore`, `@ts-expect-error` | fast-check | Test-runner fake timers |
| Python | `Enum` or `Literal` unions, dataclass variants, `match` with `assert_never` under a strict checker | `Any`, `cast`, `# type: ignore` | Hypothesis | Injected clock or a time-freezing library |
| Go | Sealed interface (unexported marker method) with a type switch. The compiler does not check exhaustiveness, so add sum-type and enum exhaustiveness linters | `any`, `interface{}`, unchecked type assertions | rapid, or native fuzzing (CI must pass `-fuzz`; plain `go test` replays only the seed corpus) | Injected clock interface |
| Rust | `enum` with `match` and no `_` arm on domain enums | `unwrap` and `expect` on domain paths, `as` numeric casts, wildcard arms | proptest | Paused runtime clock |
| Elixir | Tagged tuples or structs with function-head pattern matching. A missing clause fails at runtime, not at compile time, so enumerate the variants in a test | Catch-all clauses, `term()` and `any()` specs | StreamData | Injected clock module |
| Swift | `enum` with associated values, `switch` without `default` | `Any`, `as!`, `try!`, implicitly unwrapped optionals | SwiftCheck, or exhaustive parameterized tests for finite domains | Injected `Clock` |

## 10. Compatibility constraints

The day-one design still has to be reached from the system that exists.

- **Rolling deploys** run old and new code at the same time. A changed transition table, payload shape, or enum must be readable by both versions for one release.
- **Queued and scheduled work** carries payloads written by old code. Consumers accept both shapes until the queue drains.
- **Deployed clients**, mobile ones especially, keep calling old contracts. Removing a field or state is a contract change and a sign-off item.
- **Order schema changes as expand, migrate, contract**: add the new shape; ship code that tolerates both; migrate data; ship code that uses only the new shape; remove the old shape last. State this order in the pull request.
