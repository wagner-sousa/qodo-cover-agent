# JavaScript / Vitest adapter

## Detect

- Language: JavaScript.
- Test runner: Vitest with the V8 coverage provider.
- Coverage format: Cobertura XML. Confirm the Vitest configuration before passing the report to `cover-agent`.

The upstream Qodo Cover repository documents a vanilla JavaScript example using Vitest. It does not document enough to build React or TypeScript Qodo commands from the README alone.

## Focused coverage command

Use the project's configured coverage script. The upstream `js_vanilla` example uses:

```sh
npm run test:coverage
```

Its verified `package.json` and Vitest configuration are:

```json
{
  "scripts": {
    "test": "vitest",
    "test:coverage": "vitest run --coverage"
  },
  "devDependencies": {
    "@vitest/coverage-v8": "^1.6.0",
    "vitest": "^1.6.0"
  }
}
```

```js
coverage: {
  provider: 'v8',
  reporter: ['text', ['cobertura', { file: 'coverage.xml' }]],
}
```

The CLI consumes the generated `coverage.xml` as a Cobertura report.

## Runner and source mapping

The upstream example includes:

- source modules such as `github.js`;
- behavior modules such as `ui.js`;
- tests such as `ui.test.js`.

Do not assume a fixed `src/` or `tests/` layout. Resolve the real source and test paths for the requested target.

Only use a focused test command when the project explicitly supports it. Do not invent a file-specific Vitest invocation from the README alone.

## Focused validation

Use the project's default test command for the target when it is explicitly documented. Otherwise run the project's configured full suite command.

## Full validation

Use the project's declared validation command. Do not change the Vitest provider, reporters, globals, or environment unless the project approves the change.

## Runtime constraints

Generated tests must use the project's JavaScript syntax, test APIs, DOM or browser abstraction, fixture style, and timeout behavior.

Generated tests must not require:

- network access;
- unmocked browser behavior outside the configured test environment;
- timing-dependent assertions;
- hidden global state;
- services unavailable in the ordinary development container.

## Generation parameters

- Desired coverage: CLI default `70` unless the project specifies another target.
- Max iterations: `3` for a first run.
- Coverage type: `cobertura`.
- Additional instructions: include async behavior, mocking expectations, DOM environment rules, and forbidden external dependencies.

## Validation gates

- Run the coverage command before the CLI call to create a valid initial report.
- Confirm the coverage report timestamp or content changes after each test-command run.
- Reject generated tests that modify production files or depend on non-project services.
- Run focused validation and the project's full validation after curation.

## Limits

Do not add React or TypeScript Qodo commands to this adapter from their app READMEs alone. Those documents show `npm test` but do not show a verified coverage command. Use the project-adapter template for those stacks.