# Generated test review

Review each generated test independently. A generator cannot decide that its output is correct.

## Mandatory checks

Accept a test only when it:

- covers observable behavior rather than implementation internals;
- contains at least one meaningful assertion;
- tests one behavior per method or case;
- follows the adapter and project style guide;
- uses compatible language and framework syntax;
- runs deterministically without sleep, network, randomness, timeouts, or ordering dependence;
- does not modify production files.

Reject when the output:

- only checks that code runs without an exception;
- repeats another generated or existing test;
- uses assertions that can never fail;
- changes requirements to fit the implementation;
- relaxes a strict behavior to make the test pass;
- uses modern language or framework APIs unavailable in the target runtime;
- creates an object, record, job, or external resource outside the approved test scope;
- hides failures with broad exception swallowing.

## Curation rules

- Prefer narrow tests for isolated units.
- Prefer explicit fixtures over hidden or shared mutable state.
- Keep scenario names and comments in the language required by the project.
- Keep exact assertions instead of approximate output matching when behavior is deterministic.
- Remove generated setup, helpers, and fixtures that are not needed by an accepted test.
- Keep accepted tests in the project's canonical location. Keep generated experiments separate until accepted.

## Coverage accounting

- Report coverage only after validation passes.
- If a generated test fails validation, exclude it from coverage accounting.
- If full line coverage is reachable only with a weak assertion, report the covered lines and explain why the proposed test was rejected.
- If a generated test was rolled back because it did not increase coverage, report that outcome instead of forcing another redundant test.
- Never change production code to improve reported coverage.

## Acceptance record

For each proposed target, record:

- tests accepted;
- tests rejected, with one reason each;
- commands used;
- focused results;
- full project validation results;
- production files changed, normally none;
- test files changed;
- coverage before and after, if available.