# Research coding guide

Shared rules and a review skill for AI agents that write code in research projects. Each project
refers to this directory; the rules are written once and used by all projects.

The rules come from the agent instructions of two open-source LLM-serving projects that are
mostly written with AI agents, NVIDIA Dynamo and vLLM (read on 2026-12-16), changed for research
work: code is built and run locally or on a cluster, and changes are committed directly. Pull
requests, CI, DCO sign-off, CODEOWNERS, and API deprecation rules were not taken.

## Contents

| File | Purpose | Loaded |
|---|---|---|
| `CORE.md` | Working agreement, design and code rules, third-party code, results, tests, workflow | every task |
| `guides/experiments.md` | Measurement rules: one variable, engagement, series, noise floor, implausible results, plan review for a new series | before measurements |
| `guides/review.md` | Review focus and finding format | during reviews |
| `guides/python.md` | Python rules | when writing Python |
| `guides/agent-docs.md` | How to write agent documentation, and how to handle forks | when editing agent docs |
| `templates/` | `AGENTS.md`, `CLAUDE.md`, and `review.md` for a project | when setting up a project |
| `skills/research-code-review/` | The review skill (`/research-code-review` in Claude Code, `$research-code-review` in Codex) | on demand |

## Use it in a project

1. Copy `templates/AGENTS.md` and `templates/CLAUDE.md` to the project root, and fill in
   `AGENTS.md`. If the project already has an `AGENTS.md` or `CLAUDE.md`, move its content into
   the template sections instead of replacing it.
2. Optional: copy `templates/review.md` to `agent_docs/review.md` when the project has concerns
   that the shared review does not cover.
3. Start a new agent session in the project. Claude Code asks once to allow the import of a file
   outside the project; allow it.

Codex does not resolve `@` imports. The template also tells the agent in plain text to read
`CORE.md`, so Codex reads it with its tools.

## Install the review skill (once per machine)

```bash
ln -s ~/Documents/Agents/research-coding-guide/skills/research-code-review ~/.claude/skills/research-code-review
ln -s ~/Documents/Agents/research-coding-guide/skills/research-code-review ~/.codex/skills/research-code-review
```

## Other machines

Projects refer to `~/Documents/Agents/research-coding-guide/`. On another machine (for example a
cluster login node), put a copy of this directory at the same path under the home directory, and
install the skill there too. Keep this directory under version control, so that every machine can
use the same version.

## Change the rules

- Change a rule here, not in a project. A project overrides a rule in its own `AGENTS.md` and
  gives the reason.
- Follow `guides/agent-docs.md`.

## Sources

- Dynamo (`ai-dynamo/dynamo`): `AGENTS.md`, `.ai/python-guidelines.md`, `.ai/pytest-guidelines.md`,
  `.coderabbit.yaml`, `.github/review-prompts/`, `skills/pr-checklist`, `agent-docs/rules/`,
  `agents/hypothesis-challenger`.
- vLLM (`vllm-project/vllm`): `AGENTS.md`, `docs/contributing/editing-agent-instructions.md`,
  `docs/contributing/agent-workflow.md`, `tests/AGENTS.md`, `vllm/v1/kv_offload/CODE_PRINCIPLES.md`
  and `ARCHITECTURE.md`, `.agents/skills/pr-checklist`.
