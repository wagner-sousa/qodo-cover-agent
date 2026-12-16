# Python / pytest adapter

## Detect

- Language: Python.
- Test runner: pytest with `pytest-cov`.
- Coverage format: Cobertura XML. Confirm the report root element before passing it to `cover-agent`.

The upstream Qodo Cover README documents this stack. Use its commands as the baseline. Adapt only when the project's own configuration requires it.

Use pytest fixtures for setup and teardown. Follow the project's test discovery rules; default pytest discovery uses `test_*` names. Keep coverage generation with `pytest-cov` when the project already uses it. Do not add other pytest plugins unless the project declares them.

## Focused coverage command

Target the source module when the project uses a package:

```sh
pytest <target-test> \
  --cov=<source-module> \
  --cov-report=xml:<coverage-report> \
  --cov-report=term
```

A whole-project example from the upstream README is:

```sh
pytest --cov=. --cov-report=xml --cov-report=term
```

The CLI consumes `coverage.xml` as a Cobertura report.

## Focused validation

```sh
pytest <target-test>
```

## Full validation

Use the project's declared full check. If none exists, run the repository's default `pytest` command in the same environment. Do not add plugins or options that the project does not use.

## Runtime constraints

Read project configuration before generation:

- `pyproject.toml`;
- `pytest.ini`;
- `setup.cfg`;
- `tox.ini`;
- `requirements*.txt`;
- project test documentation.

Generated tests must use the project's Python version, test framework, fixture style, and assertion style. Do not require network, real external services, or unapproved database access.

## Generation parameters

- Desired coverage: CLI default `70` unless the project specifies another target.
- Max iterations: `3` for a first run.
- Coverage type: `cobertura`.
- Additional instructions: include project test style, forbidden external dependencies, and the target class or function when the file contains several.

## Validation gates

- Run the focused coverage command before the CLI call to create a valid initial report.
- Confirm the coverage report timestamp or content changes after each test-command run.
- Reject generated tests that modify production files or bypass project fixtures.
- Run focused validation and the project's full validation after curation.

## Upstream example

The upstream README uses:

```sh
cover-agent \
  --source-file-path "templated_tests/python_fastapi/app.py" \
  --test-file-path "templated_tests/python_fastapi/test_app.py" \
  --project-root "templated_tests/python_fastapi" \
  --code-coverage-report-path "templated_tests/python_fastapi/coverage.xml" \
  --test-command "pytest --cov=. --cov-report=xml --cov-report=term" \
  --test-command-dir "templated_tests/python_fastapi" \
  --coverage-type "cobertura" \
  --desired-coverage 70 \
  --max-iterations 10
```

Use this as a shape reference. Resolve paths and commands for the actual project.