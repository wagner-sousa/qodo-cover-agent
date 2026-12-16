# Generated test review

Review each generated test independently. A generator cannot decide that its output is correct.

Use `testing-strategy.md` to decide what kind of test was requested. Use this file to decide whether the generated test is good enough to keep.

## Mandatory checks

Accept a test only when it:

- covers observable behavior rather than implementation internals;
- contains at least one meaningful assertion;
- tests one behavior per method or case;
- uses multiple assertions only when they verify one logical outcome;
- follows the adapter and project style guide;
- uses compatible language and framework syntax;
- runs fast, automatically, with self-verifying assertions, and is timely for the change;
- runs deterministically without sleep, network, real time, randomness, ordering dependence, or hidden global state;
- uses project fixtures, injected clocks, and injected dependencies instead of constructing real external services;
- selects mocks explicitly and does not over-mock the behavior under test;
- does not modify production files;
- fails when the behavior it claims to protect is broken.

Reject when the output:

- only checks that code runs without an exception;
- repeats another generated or existing test;
- uses assertions that can never fail;
- changes requirements to fit the implementation;
- relaxes a strict behavior to make the test pass;
- uses modern language or framework APIs unavailable in the target runtime;
- creates an object, record, job, or external resource outside the approved test scope;
- hides failures with broad exception swallowing;
- depends on another test, shared mutable state, or execution order;
- groups unrelated assertions that hide which behavior failed;
- ignores relevant boundary values or edge cases;
- treats a retry as safe without checking idempotency, such as no double charge or duplicate record;
- checks that rate-limit configuration exists without checking that throttling actually applies;
- misses obvious change-specific cases such as expired sessions, failed retries, or API timeouts when the adapter allows them.

## Mutation-style check

Before acceptance, try to break the protected behavior:

- flip a condition;
- remove a guard;
- corrupt a boundary value;
- invert a state transition.

The generated test must fail. If it still passes, reject it as weak. Report this as a qualitative mutation-style check. Do not call it a formal mutation score unless a mutation tool produced the score.

A passing test on clean code is not proof by itself. When practical, verify the test fails on a deliberately broken variant.

## Curation rules

- Prefer narrow tests for isolated units.
- Prefer explicit fixtures over hidden or shared mutable state.
- Keep scenario names and comments in the language required by the project.
- Keep exact assertions instead of approximate output matching when behavior is deterministic.
- Use stable constants for shared test data instead of repeated literals.
- Remove generated setup, helpers, and fixtures that are not needed by an accepted test.
- Keep accepted tests in the project's canonical location. Keep generated experiments separate until accepted.
- Add requirement IDs or change references only when the project has a convention.

## Coverage accounting

- Report coverage only after validation passes.
- If a generated test fails validation, exclude it from coverage accounting.
- Do not count a flaky test as coverage evidence.
- Prefer a compact targeted test over a long broad test that duplicates existing coverage.
- If full line coverage is reachable only with a weak assertion, report the covered lines and explain why the proposed test was rejected.
- If a generated test was rolled back because it did not increase coverage, report that outcome instead of forcing another redundant test.
- Never change production code to improve reported coverage.

## Acceptance record

For each proposed target, record:

- tests accepted;
- tests rejected, with one reason each;
- source diff, commit, ticket, or requirement reference when available;
- commands used;
- focused results;
- full project validation results;
- mutation-style check result;
- production files changed, normally none;
- test files changed;
- coverage before and after, if available.

## Sources

See `bibliography.md` for the Qodo blog articles behind these checks.
