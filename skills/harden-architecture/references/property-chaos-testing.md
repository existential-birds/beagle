# Property and Chaos Testing

Formal specs check the model. Property and chaos tests check the implementation under messy inputs. Use the repository's existing property-testing library; add one only when none exists.

## Contents

1. Determinism rules
2. Pure-core invariant catalog
3. Reducer properties
4. Chaos matrix
5. "No user stuck" as checkable properties
6. Simulation harness shape
7. Fake time

## 1. Determinism rules

A flaky property test is worse than no test, because people learn to re-run it.

- **Seeds.** Use a fixed seed in CI, or log the seed on failure so one re-run reproduces it.
- **Budgets.** Bound the case count and give the suite a CI time budget.
- **Regressions.** Commit each shrunk counterexample as a named example test next to the property.
- **No real world.** No real network, wall clock, or sleep. Drive time with a fake clock.
- **Hostile generators.** Generate invalid, boundary, and unknown values, not only well-formed shapes: empty collections, maximum sizes, unknown enum members, `null` and missing optionals, mixed casing, negative and zero amounts.

## 2. Pure-core invariant catalog

| Invariant | Statement | Typical targets |
|-----------|-----------|-----------------|
| Idempotency | `normalize(normalize(x)) = normalize(x)`; `merge(x, x) = x`; `apply(apply(s, r), r) = apply(s, r)` | Normalizers, merge functions, retried handlers |
| Round trip | `decode(encode(x)) = x` | Codecs, serializers, URL and query state |
| Conservation | A total is unchanged by the operation | Transfers, allocations, inventory moves |
| Boundedness | The output stays inside declared limits | Quotas, pagination, backoff, scoring |
| Monotonicity | Progress never moves backward | Status progressions, version counters, high-water marks |
| Commutativity and associativity | Order of application does not change the result | Event merges, conflict resolution |
| Comparator laws | Three-way: `cmp(a, b)` and `cmp(b, a)` have opposite signs; transitive; when `cmp(a, b) = 0`, `cmp(a, c)` and `cmp(b, c)` have the same sign for every `c`. `less`-style: irreflexive, asymmetric, transitive, with transitive incomparability | Sort keys, ranking, precedence rules |
| Legal states only | No input sequence produces a state outside the closed type | Reducers, transition functions |
| Model equivalence | Random command sequences give the same observable result as a simple reference model | Caches, queues, stateful stores |
| Metamorphic | A known input change causes a known output change | Search, filtering, pricing |

## 3. Reducer properties

For every state `s` and every event `e`, including events that are invalid in `s`:

- `reduce(s, e)` returns a member of the state type and never throws.
- An event that is invalid in `s` leaves the state unchanged or moves to an explicit error state. It never yields a partially updated state.
- Applying the same event twice gives the same result as applying it once, wherever duplicate delivery is possible.

When the state and event types are small and finite, enumerate every pair instead of sampling.

## 4. Chaos matrix

Fuzz these against the real reducer or store with a fake transport and fake clock:

- **Timing.** Random latency, responses arriving out of request order, timeouts, requests that never answer.
- **Failure.** Aborts and cancellations, 5xx responses, HTML error bodies where JSON is expected, malformed or truncated payloads.
- **Shape.** Missing, `null`, and unknown optional fields; unknown enum values; mixed casing.
- **Delivery.** Duplicate delivery, replays after reconnect, offline to online transitions.
- **Lifecycle.** Cold reload mid-flow, navigation away and back, rapid retry, unmount while a request is in flight.
- **Concurrency.** Two tabs or two devices mutating the same record.
- **Clocks.** Client clock ahead of or behind the server.

## 5. "No user stuck" as checkable properties

"No infinite spinner, blank screen, dead action, or contradicting views" becomes six assertions.

Checked after every step:

1. **Every state renders.** Each member of the view-state type maps to a defined, non-empty view. No state falls through to a blank screen.
2. **No stale apply.** For reads, a response is never applied after a response to a later-issued request for the same key has been applied.
3. **Siblings agree.** Views derived from the same source state never disagree. Derive them from one reducer and assert equality of the shared fields.

Checked at quiescence, meaning after the fake clock has advanced past the declared maximum request timeout with no further input:

4. **Bounded loading.** No view is loading. A request with no client timeout can never satisfy this and is itself a finding: a hung request must not hold the spinner forever.
5. **A live exit exists.** Every state that is not success exposes at least one enabled action (retry, go back, dismiss, sign in again), and firing it changes the state or issues a request.
6. **Nothing leaks.** After unmount or scope disposal, the count of pending timers, listeners, and subscriptions is zero.

"Last request wins" is sound for reads only. Two concurrent writes can be applied by the server in either order, so serialize or version writes and show the server-confirmed result instead of assuming the client's order.

## 6. Simulation harness shape

1. Generate a schedule: a list of user actions, transport outcomes with delays (including "never answers"), and lifecycle events.
2. Drive the production reducer or store with a fake transport and a fake clock.
3. Check the step properties after each event.
4. Advance the fake clock past the maximum request timeout, then check the quiescence properties.
5. On failure, print the seed and the shrunk schedule.

Keep the harness outside production code and reuse it across flows by swapping the generator and property set.

## 7. Fake time

- Replace real sleeps and timer waits in unit tests with the test runner's fake timers or an injected clock.
- Use the async-aware advance so promise callbacks flush between ticks.
- Keep real time only in tests that exercise real I/O.
- Record suite wall-clock before and after.
