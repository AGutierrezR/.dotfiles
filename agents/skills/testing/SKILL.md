---
name: testing
description: Testing practices and test-suite audit. Use when reviewing, improving, or auditing tests; deciding which tests are good, redundant, or missing; or enumerating edge cases and scenarios for a unit of behavior.
---

# Testing

A test is a specification of behavior through a public interface. This skill is the reference for judging and improving tests: the audit process, the verdict categories, the improvement moves, and the scenario catalog.

When exploring the codebase, read `CONTEXT.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching. For the definition of a good test and the anti-patterns, see the `tdd` skill — do not restate them here.

## Audit process

Run this when asked to review or improve a test suite. Work the steps in order; each ends on a checkable criterion.

### 1. Map the seams under test

Identify the public interfaces and the behaviors they promise. Note invariants, preconditions, postconditions, and error contracts.

- Output: a list of seams + the behaviors each exposes.
- Done when: every behavior the code is supposed to provide is named, and you can point at the code that implements it.

### 2. Read the existing tests

Read each test and state, in one line, what behavior it claims to verify. If you cannot state it, the test has no clear intent — flag it.

- Done when: every test has a one-line intent statement, or is flagged "intent unclear".

### 3. Classify each test

Assign one verdict per test from the categories below. A test can earn more than one flag; record the primary one.

- Done when: every test has a verdict and a one-line reason.

### 4. Find the gaps

Walk the seams from step 1 against the scenario catalog in [`scenarios.md`](scenarios.md). For each seam, mark which scenarios are covered and which are not.

- Done when: you have a coverage matrix (seam × scenario) with covered/missing for each cell, and a list of missing tests with the scenario that motivates each.

### 5. Recommend

Produce the verdict summary and an action list (keep / delete / rewrite / add), ordered by risk. Prefer deleting redundant tests over rewriting them; prefer rewriting over adding when the intent is right but the execution is weak.

- Done when: every existing test and every gap has an explicit action, and the user can act on the list without further questions.

## Verdict categories

- **Good** — verifies a real behavior through a public interface; independent, deterministic, fast; assertion comes from an independent source of truth.
- **Redundant** — asserts a behavior already covered by another test (same seam, same scenario, same outcome). Delete.
- **Weak** — intent is right but execution is loose: assertion too broad ("didn't throw", "truthy"), flaky, slow, or coupled to implementation. Rewrite.
- **Tautological** — expected value is computed the same way as the code (e.g. `expect(add(a,b)).toBe(a+b)`). Can never fail; rewrite with an independent expected value.
- **Implementation-coupled** — tests internals, private methods, or verifies via a side channel. Breaks on refactor with no behavior change. Rewrite at the seam.
- **Wrong seam** — tests at a seam that cannot exercise the real bug/behavior pattern (e.g. single-caller test for a multi-caller bug). Relocate or delete.
- **Misleading** — name or structure implies a behavior the test does not actually verify. Rename or rewrite.

## Improvement moves

When rewriting or adding, apply these:

- **Name the behavior, not the function.** `user can checkout with valid cart`, not `test_checkout`.
- **One concept per test.** Multiple assertions are fine if they describe one behavior; split when two behaviors are verified.
- **Arrange / Act / Assert** with a single Act. Multiple Acts = multiple tests.
- **Assert on the symptom, not a proxy.** Assert the exact output the user cares about.
- **Independent expected values.** Literals, worked examples, or spec values — never recompute like the code.
- **Boundary values, not middles.** Off-by-one and empty are where bugs live.
- **Error paths are behaviors.** Every documented error contract gets a test.
- **Determinism.** Pin time, seed RNG, isolate filesystem and network, freeze concurrency where relevant.
- **Speed.** If a test needs a real DB/network, justify it; otherwise use fakes at the boundary.
- **Mock at boundaries, not internals.** Prefer fakes over mocks; mock only what you do not own.

## Output format

When auditing, report:

1. **Seams & behaviors** (step 1 output).
2. **Verdict table**: test → verdict → reason.
3. **Coverage matrix**: seam × scenario → covered/missing.
4. **Action list**: ordered, with keep/delete/rewrite/add and a one-line rationale. Include the concrete missing tests to add, each tied to a scenario from [`scenarios.md`](scenarios.md).

Keep the report tight. No prose around the tables beyond one-line rationales.