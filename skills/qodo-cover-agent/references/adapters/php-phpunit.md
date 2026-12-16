# PHP / PHPUnit adapter

This adapter is project-derived, not an upstream Qodo Cover example. The official Qodo Cover repository does not document a PHP example.

## Detect

- Language: PHP.
- Framework: project may use any framework. The adapter does not assume one.
- Runner: PHPUnit.
- Coverage format: prefer a format accepted by the installed CLI. PHPUnit commonly emits Clover; bridge Clover to Cobertura only when the adapter's verified command documents the conversion.

## Paths

- Locate the project root with the skill rule.
- Locate the PHPUnit binary under the project vendor directory. Do not use a globally installed PHPUnit unless the project explicitly declares it.
- Use a temporary coverage configuration only when the project config cannot focus the target safely.
- Keep generated reports under the project's ignored build area.

## Focused coverage command

Use the real PHPUnit binary and a verified project configuration:

```sh
php <phpunit-binary> \
  --configuration <coverage-config> \
  --testsuite Unit \
  --filter <test-filter> \
  --coverage-clover <coverage-report>
```

If the PHPUnit binary is not executable in the execution environment, stop and report the missing prerequisite. Do not silently switch to host PHP or another runner.

When the runner emits Clover and `cover-agent` cannot consume it, use an adapter-documented bridge that preserves executable line hits. Follow `references/coverage-formats.md`. Do not pass `phpunit.xml` as the coverage report.

## Focused validation

```sh
php <phpunit-binary> <target-test>
```

## Full validation

Use the project's declared complete PHPUnit or project check command. Do not run a full database suite as the focused validation command.

## Runtime constraints

Generated tests must use the runtime's PHP version and PHPUnit version. Check those from the execution environment before generation.

Generated tests must not require:

- a real database;
- network access;
- a real queue or broker;
- a real HTTP service;
- a real filesystem outside the approved test scope.

Prefer in-memory doubles, deterministic fixtures, and one observable behavior per test.

## Generation parameters

- Desired coverage: CLI default `70` unless the project specifies another target.
- Max iterations: `3` for a first run.
- Max run time: choose from observed suite duration and keep it proportional.
- Additional instructions: include the detected PHP and PHPUnit versions, allowed test style, and forbidden dependencies.

## Validation gates

- Hash all tracked and untracked project files before generation.
- Permit edits only in the target test file and configured artifacts.
- Reject generated output that edits production files or uses unavailable APIs.
- Run focused validation, then the project's full validation.
- Report exact commands and results.

## Unknowns

The adapter cannot supply a fixed vendor path, container name, config path, test suite, or project test guide. Stop until the project owner provides or verifies those facts.