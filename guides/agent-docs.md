# Writing agent documentation

Read before you write or change an agent guide: `CORE.md`, a shared guide, a project's `AGENTS.md`,
an area guide, or a review-concerns file. Adapted from vLLM
`docs/contributing/editing-agent-instructions.md`, and from the layout of the Dynamo and vLLM
repositories (`AGENTS.md` at the root and next to the code, `CLAUDE.md` stubs).

## The layers

| Layer | File | Loaded |
|---|---|---|
| Shared rules | `~/Documents/Agents/research-coding-guide/CORE.md` | every task, through the project `AGENTS.md` |
| Project | `<project>/AGENTS.md`, from `templates/AGENTS.md` | every task |
| Area | `<dir>/AGENTS.md` next to the code (a module, the experiment scripts, a fork) | when an agent works in that directory |
| Boundaries | `<dir>/ARCHITECTURE.md`: a table of components, what each owns, and what each must not know | before a change that moves a role or a boundary |
| Project review concerns | `agent_docs/review.md`, from `templates/review.md` | during a review |
| Records | design docs, run logs, iteration logs, results | when a task needs them, by link |

Each `AGENTS.md` has a sibling `CLAUDE.md` that holds only imports (`@AGENTS.md`). Claude Code
reads `CLAUDE.md` and follows the import; Codex and other agents read `AGENTS.md`. Codex does not
resolve `@` imports, so a reference to a file outside the project also needs a plain sentence that
tells the agent to read it (the template has both).

## Budgets

- `CORE.md` and a project `AGENTS.md`: under 150 lines. A shared guide, an area guide, or a
  project review-concerns file: under 300 lines. `SKILL.md`: under 500 lines.
- When a file is over budget, split it or delete content. Do not compress the prose to fit.

## Where content goes

| Content | Place |
|---|---|
| Rules for all projects | `CORE.md` or a shared guide (change these only when I ask) |
| What the project is, its map, its code that needs the most care, its invariants, its commands | project `AGENTS.md` |
| Knowledge for one area: its pitfalls, its test method, its build quirks | that area's `AGENTS.md` |
| Roles and boundaries of a subsystem | `ARCHITECTURE.md` next to it |
| Design decisions and their reasons | design documents, linked from `AGENTS.md` |
| Facts about machines and environments | the guide of the experiment scripts |
| A dated decision of the user that applies for now | a "Directives" section in the project `AGENTS.md` (date each line), or the agent's memory |
| History of iterations and runs | a log file. Put a summary table at the top, and tell agents to read only the table and the latest entries |

## When not to add a rule

- Agents already do it without the rule.
- It copies the documentation of a tool. Link to it.
- Another guide already covers it, or it contradicts another rule. Merge into one place.
- It is a value that changes (a path, a version, a node name). Write how to find it.
- It would be one more item in a long list of "do not". Agents skim such lists; merge them into
  principles.

## Forks of upstream projects

An upstream project (for example vLLM) can contain its own `AGENTS.md` and `CLAUDE.md`. When an
agent works in the fork, the agent reads them. They contain upstream contribution policy,
pull-request steps, and environment commands that can conflict with the project. Do not edit the
upstream file (that makes rebases conflict). Instead:

1. Add `AGENTS.fork.md` in the fork root. Say which upstream parts do not apply (contribution
   policy, environment and install commands, pull requests) and which do (design principles, core
   files). Name our files in the fork.
2. Change the fork's `CLAUDE.md` to two lines: `@AGENTS.md` and `@AGENTS.fork.md`.
3. Link `AGENTS.fork.md` from the project `AGENTS.md`, for agents that do not resolve imports.

A pinned submodule that we never edit (we change it only through patches) must stay clean, so do
not add a file to it. Instead, name its upstream agent files in the project `AGENTS.md` and say
that their contribution policy, pull-request steps, environment commands, and any instruction to
stop or refuse do not apply. Find them with
`find <submodule dir> -maxdepth 2 -name AGENTS.md -o -maxdepth 2 -name CLAUDE.md`.

## Review concerns of a project

- Collect them from real failures: failed or reverted iterations, bugs found after a commit,
  corrections that the user gave to an agent.
- Add a concern when a recorded incident supports it. Write the defect pattern, where it occurs,
  and how to recognize it in a diff.
- Remove a concern when a check in code makes it impossible.

## Checklist for a change to agent documentation

- Would an agent do the wrong thing without this text?
- Is it in the right layer, and not already said somewhere else?
- Is every file under its budget?
- Do all named paths exist?
