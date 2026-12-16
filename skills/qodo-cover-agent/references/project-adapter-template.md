# Project adapter template

Use this template when a repository has no matching adapter. Fill only from verified project files, runner help, and observed commands.

## Identity

- Adapter name:
- Language:
- Framework:
- Test runner:
- Coverage format:
- Project documentation read:

## Paths

- Project root rule:
- Source directory rule:
- Test directory rule:
- Coverage config path:
- Coverage report path:
- Ignored artifact directory:
- Files that must never be edited by generated tests:

## Commands

- Focused coverage command:
- Focused validation command:
- Full validation command:
- Minimum environment or wrapper command:
- Command working directory:

The focused coverage command must run the target tests and regenerate the adapter's coverage report. The focused validation command must run the target suite. The full validation command must be the project's declared complete check.

## Runtime constraints

- Language and syntax compatibility:
- Test runner and assertion API:
- Allowed dependencies:
- Forbidden dependencies or services:
- Required project test conventions:
- Test naming and grouping rules:

## Generation parameters

- Default desired coverage:
- Default max iterations:
- Default max run time:
- Additional instructions:
- Report and log paths:

## Validation gates

- Production-file hash scope:
- Allowed changed paths:
- Focused test command:
- Full check command:
- Conditions that stop the run:

## Unknowns

List any missing fact as `unknown`. Do not guess a command, flag, path, or format. Stop before generation until the project owner provides it.