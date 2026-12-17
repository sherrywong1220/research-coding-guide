# <Project name> — Agent Guide

<!-- Template from templates/AGENTS.md of the research coding guide.
     Fill every <...> and delete sections that do not apply. Put a CLAUDE.md next to this file:
     copy templates/CLAUDE.md (one import line for this file). The guide must be at
     .research-coding-guide/ in the project root (see the guide's README). -->

## Shared rules

This project follows the shared research coding guide, which is at `.research-coding-guide/` in the
project root. Read `.research-coding-guide/CORE.md` before any task. Where this file differs from
it, this file wins.

@.research-coding-guide/CORE.md

## Project

<Two to four sentences: the research question, the target venue, and the current phase or branch.
Link the design documents and the paper outline; do not copy them here.>

## Repository map

| Path | Contents |
|---|---|
| `<dir>/` | <our main code> |
| `<dir>/` | <experiment scripts and how runs are organized> |
| `<dir>/` | <results> |
| `<third_party>/` | <pinned upstream code; which parts are ours> |

## Code that needs the most care

- **Hot path:** <files on the path that the paper measures>.
- **Correctness oracles:** <reference implementations, digests, golden outputs, the tests that
  judge results>.
- **Baselines:** <files and pristine upstream copies that the baseline arms use>.

## Invariants

<The semantic rules that the code must keep, one per line. Reviews check them. Example: "After an
update returns, every reader sees the complete new version.">

## Commands

- **Environment:** <how to activate it; where it differs per machine>
- **Build:** <command>
- **One test / one file:** <command>
- **Run an experiment:** <command or link to the guide of the experiment scripts>

## Local guides

- Review concerns of this project: `agent_docs/review.md`
- <area>: `<dir>/AGENTS.md`
- <fork>: `<fork>/AGENTS.fork.md` (which upstream rules apply)

## Project overrides

<Only what differs from CORE.md, with the reason. Delete this section if there is nothing.>

## Directives

<Dated decisions of the user that apply for now. Example: "2026-11-13: do not fix test X; do not
ask again." Delete lines that no longer apply.>
