# qodo-cover-agent

![License](https://img.shields.io/badge/license-Apache--2.0-blue)
[![skills.sh](https://skills.sh/b/wagner-sousa/qodo-cover-agent)](https://skills.sh/wagner-sousa/qodo-cover-agent)
[![agentskills.io](https://img.shields.io/badge/agentskills.io-compatible-000000?logo=agentskills)](https://agentskills.io)

A shareable coding-agent skill for Qodo Cover `cover-agent`.

This is an unofficial community skill. It is not maintained by Qodo. The upstream Qodo Cover repository has been unmaintained since 2025-06-15.

The skill treats Qodo Cover as a test-generation assistant. Generated tests are proposals until the project reviews and validates them.

## About

The skill detects the project stack, loads the matching adapter, selects the requested generation mode, verifies prerequisites, builds a verified `cover-agent` command, protects production files, reviews generated tests with a mutation-style check, validates them, and reports the result.

It does not install the CLI, install dependencies, change model or API configuration, edit production code to reach a coverage target, or commit generated tests without review.

## Installation

Install with the skills CLI:

```sh
npx skills add wagner-sousa/qodo-cover-agent
```

For an explicit target:

```sh
npx skills add wagner-sousa/qodo-cover-agent --agent claude-code
```

Restart the agent after installation.

Claude Code plugin marketplace is also supported:

```text
/plugin marketplace add wagner-sousa/qodo-cover-agent
/plugin install qodo-cover-agent@qodo-cover-agent
```

## Layout

```text
.claude-plugin/
  marketplace.json
  plugin.json
skills/qodo-cover-agent/
  SKILL.md
  agents/openai.yaml
  project-adapters/
    .gitkeep
  references/
    cli-contract.md
    coverage-formats.md
    generated-test-review.md
    testing-strategy.md
    bibliography.md
    project-adapter-template.md
    adapters/
      php-phpunit.md
      python-pytest.md
      javascript-vitest.md
LICENSE
README.md
```

`SKILL.md` is the source of truth. Host files contain metadata only. Do not duplicate skill rules into host-specific files.

A `skills.sh.json` file is not needed. This repository has one skill in the standard `skills/` directory.

## Project adapters

Project-specific rules belong in `project-adapters/` inside the installed skill directory. This repository tracks only `.gitkeep` there. Real adapter files are owned and versioned by the consuming project.

The skill resolves adapters in this order:

1. an explicit adapter path supplied by the user;
2. `project-adapters/project.md`;
3. `project-adapters/<language>-<framework>-<runner>.md`;
4. `project-adapters/<language>-<runner>.md`;
5. shared adapters in `references/adapters/`;
6. `references/project-adapter-template.md`.

Use `references/project-adapter-template.md` as the source of fields for `project.md`.

The skills CLI replaces the installed skill directory during a real update. That can remove local files from `project-adapters/`. Version that directory in the consuming project and restore it after updates:

```sh
git restore --source=HEAD -- .agents/skills/qodo-cover-agent/project-adapters/
```

Adjust the path when the host uses a different install directory.

## Requirements

- `cover-agent` available on `PATH`;
- a project with a real test runner and coverage command;
- an adapter matching the project stack, in `project-adapters/` or `references/adapters/`, or project facts supplied through `references/project-adapter-template.md`.

The skill does not install `cover-agent`, install dependencies, or change model and API configuration.

## Upstream sources

The command contract follows the installed `cover-agent --help` and the official Qodo Cover README:

- <https://github.com/qodo-ai/qodo-cover>
- <https://github.com/qodo-ai/qodo-cover/blob/main/README.md>

The Python and JavaScript adapter examples come from the upstream README and example directories. The PHP adapter is project-derived because upstream has no PHP example.

Testing principles consulted from the [Qodo testing blog](https://www.qodo.ai/blog/category/testing/) are listed in `skills/qodo-cover-agent/references/bibliography.md`.

## License

Apache-2.0. See `LICENSE`.
