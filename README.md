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

A project refers to the guide only by a path relative to its own root, `.research-coding-guide/`,
never by the place where the guide lives on a machine.

1. Put the guide at `.research-coding-guide/` in the project root, in one of two ways:
   - **Git submodule (recommended).** In the project root, run
     `git submodule add <URL of this repository> .research-coding-guide`. Every clone of the
     project, on any machine, gets the guide with `git submodule update --init`, and the project
     records which version of the rules it follows. To take newer rules, run
     `git -C .research-coding-guide pull` and commit the new pointer.
   - **Symbolic link to a local clone**, when the project must not record the guide. In the project
     root, run `ln -sfn <path to the clone> .research-coding-guide` and add
     `.research-coding-guide` to the project's `.gitignore`. Create the link again on every
     machine, and after the clone moves. Claude Code treats the linked files as outside the
     project: an interactive session asks once to allow the import, and `claude -p` does not
     load it.
2. Copy `templates/AGENTS.md` and `templates/CLAUDE.md` to the project root, and fill in
   `AGENTS.md`. If the project already has an `AGENTS.md` or `CLAUDE.md`, move its content into
   the template sections instead of replacing it.
3. Optional: copy `templates/review.md` to `agent_docs/review.md` when the project has concerns
   that the shared review does not cover.
4. Start a new agent session in the project.

Codex does not resolve `@` imports. The template also tells the agent in plain text to read
`.research-coding-guide/CORE.md`, so Codex reads it with its tools.

## Install the review skill (once per machine)

Run in the root of a clone of this repository:

```bash
mkdir -p ~/.claude/skills ~/.codex/skills
ln -sfn "$PWD/skills/research-code-review" ~/.claude/skills/research-code-review
ln -sfn "$PWD/skills/research-code-review" ~/.codex/skills/research-code-review
```

Run it again after the clone moves.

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
