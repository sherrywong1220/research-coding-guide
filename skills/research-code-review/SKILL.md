---
name: research-code-review
description: Review a code change in a research project before it is committed, or review a range of commits, against the shared research coding guide (correctness against the project's invariants, experiment validity, resources, code rules, tests, diff hygiene) and the project's own review concerns. Covers diffs inside submodules and forks. Use before a commit that changes code in a research project, when the user asks to review a change or commits, or when a project AGENTS.md or CORE.md says to run it. Complements the built-in /code-review (general bugs and CLAUDE.md rules) and /simplify (cleanups); this skill adds the research checks. Read-only unless the review ends an agreed task; never commits.
metadata:
  type: Workflow
  created: 2026-12-16
  sources: Dynamo skills/pr-checklist and .github/review-prompts; vLLM .agents/skills/pr-checklist
---

# Research code review

## Goal

A report of the defects that a change introduces, each verified against the code, in the format
of `guides/review.md` (Reporting findings). If there are none, the report says "No new findings".

Paths `CORE.md` and `guides/...` in this file are relative to the root of the shared guide: in a
project, `.research-coding-guide/` at the project root. If the project has none, use the repository
that contains this skill: `realpath <directory of this skill>/../..` (it resolves the install
symlink).

## Acceptance criteria

- **Complete scope.** The report lists what it covered: the top-level diff, the diff inside each
  submodule or fork with changes, and new files that git does not track yet. A top-level
  `git diff` shows only submodule pointers, so a review that read only that is incomplete.
- **Verified findings.** Each finding names the file and lines, the trigger, the concrete
  consequence, and the smallest correction, and you read the code that confirms that the trigger
  can happen in a configuration that the project uses. Findings that you could not confirm are
  not reported.
- **Correct sections.** Style preferences, speculation, and problems that existed before the change
  are not findings. Earlier problems go under "Noticed, not caused by this change"; questions and
  suspected regressions that need a measurement go under "Questions for the author".
- **One finding per root cause**, ordered by consequence: wrong results or broken invariants,
  then invalid measurements, then cost, then the rest.
- **Boundaries kept.** No commit. Files change only when the review ends a task that the user
  agreed on, and only for findings inside that task.

## Inputs

- The change: by default what the next commit will contain; or the commit range or files that
  the user names. Useful commands: `git status --short`, `git diff HEAD --submodule=diff`,
  `git -C <submodule> diff HEAD`, `git ls-files --others --exclude-standard` (also with `-C`).
  If the diff contains work that is neither the user's request nor this session's, ask before you
  review it.
- The shared guides: `CORE.md`, `guides/review.md`, `guides/experiments.md`, and the language
  guide for the changed files (`guides/python.md`).
- The project: its `AGENTS.md` (code that needs the most care, invariants), its review concerns
  (usually `agent_docs/review.md`), and the nearest `AGENTS.md` or `ARCHITECTURE.md` of each
  changed directory. Where the project differs from the shared guides, the project wins.

## Method (advice, adapt as needed)

- **One reviewer by default.** Run one independent reviewer agent for all sections. Only when the
  user asks for a deeper review, run reviewer agents in parallel, one per group of
  `guides/review.md` sections: (1 correctness), (2 experiment validity, with
  `guides/experiments.md`), (3 to 6, with the language guide).
- **Keep reviewers independent.** Give each reviewer the diff, its sections, the finding format,
  and the project files above. Do not give it your summary or your opinion of the change: a
  reviewer that receives the author's conclusion tends to confirm it. Ask it to follow the callers
  and callees of each changed function, not only the changed lines.
- **Verify before you report.** Read the code for each candidate finding yourself. Drop the ones
  that you cannot confirm, and merge the ones with the same root cause.
- **Do not measure.** If a performance question needs a benchmark, write it as a question with the
  measurement that would answer it.

## Output

Markdown in the conversation, with these sections in this order:

1. **Scope**: what was reviewed (paths, submodules, commit range) and the size.
2. **Findings**, or "No new findings".
3. **Noticed, not caused by this change** (omit if empty).
4. **Questions for the author** (omit if empty).

If a defect could recur and the project's review concerns do not cover it, say so at the end as a
candidate concern. Do not edit the guides from this skill.
