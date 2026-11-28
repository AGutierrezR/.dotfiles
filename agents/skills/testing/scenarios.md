# Scenario catalog

Reference for step 4 of the `testing` skill's audit process. Enumerate scenarios per seam; mark covered/missing.

## Functional

- **Happy path** — the canonical successful input produces the documented output.
- **Alternate valid inputs** — every accepted variant (formats, encodings, equivalent representations).
- **Minimal input** — smallest input that still succeeds (empty-ish but valid).
- **Maximal input** — largest accepted input (size, length, cardinality).

## Boundaries

- **Empty / zero** — empty collection, zero value, empty string.
- **Single element** — collection of size 1 (off-by-one territory).
- **Boundary values** — min, max, min±1, max±1 for numeric ranges.
- **First / last** — first and last element of an ordered collection.
- **Exact threshold** — value exactly at a limit (inclusive vs exclusive).

## Invalid / error paths

- **Missing required** — omitted field, null, undefined.
- **Wrong type** — string where number expected, etc. (if the language/API allows it).
- **Out of range** — below min, above max.
- **Malformed** — syntactically invalid input (bad JSON, bad email).
- **Conflict** — duplicate, already exists, state collision.
- **Not found** — referencing a nonexistent entity.
- **Unauthorized / forbidden** — permission denied, wrong owner.
- **External failure** — dependency times out, returns error, is unavailable.

## State & transitions

- **Initial state** — behavior on first use / empty state.
- **State transition** — each documented transition (A → B) exercised.
- **Idempotency** — repeating the same operation yields the same result.
- **Ordering** — operations applied in different orders produce correct outcomes.
- **Concurrency** — simultaneous operations don't corrupt state (if applicable).
- **Partial failure / rollback** — failure mid-operation leaves consistent state.

## Invariants

- **Conservation** — totals, counts, balances preserved across operations.
- **Uniqueness** — no duplicates where uniqueness is promised.
- **Referential integrity** — references resolve; no dangling pointers.
- **Monotonicity** — sequences only grow / only shrink as promised.

## Side effects & observability

- **Events emitted** — each documented event fires with correct payload.
- **Logs / metrics** — observable signals produced as specified.
- **Persistence** — state survives reload / restart where promised.
- **No side effect on read** — queries don't mutate.

## Performance (only if specified)

- **Worst-case size** — behavior at the documented scale limit.
- **Repeated calls** — no degradation or leak across N calls.