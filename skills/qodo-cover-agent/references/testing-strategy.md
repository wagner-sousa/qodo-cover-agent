# Testing strategy

Use this reference to choose what to generate and why. It does not change the CLI contract in `cli-contract.md`.

## Generation modes

Select one mode from the user request. Do not silently expand scope.

- **Target mode**: one source file, class, function, or existing test file. Generate isolated unit tests for observable behavior.
- **Diff mode**: code changed on a branch. Prefer `cover-agent --diff-coverage --branch <branch>` when the installed help confirms the flags. Keep tests within the changed behavior and its direct dependencies.
- **Regression-bug mode**: a known bug or corrected defect. First write a failing test at the exact bug boundary. Vary one input at a time. For stateful code, assert state after each operation in a sequence.
- **Sanity mode**: a hotfix or narrow change where the full suite is too slow. Cover the changed path plus immediate dependencies. Skip unrelated modules.
- **Whole-repo mode**: broad suite expansion only when the user explicitly asks. Do not infer it from a generic coverage goal.

Smoke checks are broad and shallow build gates. Sanity checks are narrow and deep for one change. Regression checks confirm that existing integrated behavior still works after a change. Unit tests isolate one component.

## Prioritization

When the user does not name a target, rank candidates by:

1. explicit user request or named ticket;
2. recent diff or known regression bug;
3. business-critical behavior;
4. historical defect pattern in the file or module;
5. low coverage combined with high complexity;
6. cross-file or contract impact;
7. execution time and dependency cost.

Do not choose a target only because it is easy to cover. Do not generate a weak test to raise a percentage.

## Test design

- Write one observable behavior per test.
- Multiple assertions are acceptable when they verify one logical outcome.
- Prefer pure functions and explicit inputs.
- Replace real time, randomness, clock calls, and hidden global state with injected values or project fixtures.
- Select mocks explicitly before generation. Mock at the boundary the project already treats as external.
- Avoid over-mocking. A test with everything mocked may prove nothing about the behavior.
- For stateful code, assert each meaningful state transition instead of only the final state.
- Add cross-file or contract cases when the change can affect another module and the project adapter allows it.
- Use stable constants for shared test data instead of repeated literals.

## Mutation-style check

Before accepting a generated test, try to break the behavior it claims to protect:

- flip a condition;
- remove a guard;
- corrupt a boundary value;
- invert an expected state transition.

The test must fail. If it still passes, the test is weak. Report this as a qualitative mutation-style check. Do not call it a formal mutation score unless a mutation tool produced the score.

A test that passes only on clean code is not proof. When practical, verify it fails on a deliberately broken variant.

## Traceability

When the project uses requirement IDs, tags, tickets, or change references, add them to the generated test according to project rules. If the project has no convention, mention the motivating diff or bug in the report instead of inventing a tag.

Prefer deterministic regeneration from a fixed source state over opaque automatic fixes. Record which source revision motivated the generated test.

## Budget and flakiness

- Prefer compact targeted tests over long, broad tests that duplicate existing coverage.
- Respect project budgets for suite duration and flake rate when defined.
- Do not introduce sleep, real network, real time, or random ordering to make a test pass.
- Do not quarantine a flaky generated test unless the project has an explicit quarantine process.
- Never use a flaky test as coverage evidence.

## Sources

See `bibliography.md` for the Qodo blog articles behind these rules.
