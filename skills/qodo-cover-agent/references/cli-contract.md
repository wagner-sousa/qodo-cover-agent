# CLI contract

## Authority

`cover-agent --help` is the authority for the installed binary. The observed binary was `Cover Agent v0.3.10`, but the skill must discover flags at runtime.

Do not call `--version` unless it appears in the installed help. Do not assume that a flag from another release, another tool, or another skill exists.

## Observed options

The installed help reported these options:

- `--source-file-path`: required source file.
- `--test-file-path`: required input test file.
- `--project-root`: project root.
- `--test-file-output-path`: optional output test file.
- `--code-coverage-report-path`: required coverage report.
- `--test-command`: required command used to run tests and create coverage.
- `--test-command-dir`: optional directory used to run the test command.
- `--included-files [FILES ...]`: optional extra context files.
- `--coverage-type`: coverage format; observed default `cobertura`.
- `--report-filepath`: optional generated report.
- `--desired-coverage`: desired coverage percentage.
- `--max-iterations`: maximum generation iterations.
- `--max-run-time-sec`: maximum test execution time per iteration.
- `--additional-instructions`: extra prompt text for generation.
- `--model`: model override; preserve existing configuration unless the user explicitly requests a change.
- `--api-base`: API URL override; preserve existing configuration unless the user explicitly requests a change.
- `--strict-coverage`: fail when the desired coverage is not reached.
- `--run-tests-multiple-times`: number of validation runs for generated tests.
- `--log-db-path`: optional run database.
- `--branch`: branch used by `--diff-coverage`.
- `--run-each-test-separately`: run each generated test separately.
- `--record-mode`: record LLM responses instead of replaying them.
- `--suppress-log-files`: suppress generated log files.
- `--use-report-coverage-feature-flag`: use coverage from every file in the report.
- `--diff-coverage`: generate only for the diff between branches.

## Conflicts and defaults

- `--diff-coverage` and `--use-report-coverage-feature-flag` are mutually exclusive.
- `--branch` is meaningful only with `--diff-coverage`.
- Do not set provider model or API URL just to make a command work. The installed configuration is the default.
- Do not pass a credential through `--additional-instructions`, command text, report text, or logs.
- Keep `--max-run-time-sec` and `--max-iterations` proportional to the requested task. Ask before choosing a long or repeated run.

## Invalid names to reject

The following are not accepted CLI inputs and must not be passed as flags:

- `qodo-cover generate`;
- `qodo.yaml`;
- `--changed-files`;
- `--dry-run`;
- `--interactive`;
- `--complexity-threshold`.

Equivalent behavior belongs in the skill workflow: preview before execution, interactive review before acceptance, or target selection before generation.

## Command review

Before execution, print the exact command with paths resolved and secrets omitted. Confirm that:

- source, test, and report paths are inside the approved project root;
- test command and command directory are the project's real commands;
- every flag exists in the installed help;
- artifact paths are ignored by the project or written to the configured build area.

Do not execute a command whose paths resolve outside the project root or whose coverage command is not verified by a dry run.