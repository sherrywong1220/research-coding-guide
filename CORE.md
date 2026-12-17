# Research Coding Guide — Core

Shared rules for agents that write code in systems research projects. A project includes this
file from its `AGENTS.md`. **Where the project's `AGENTS.md` differs from this file, the project
wins.**

Read these guides only when the task needs them. Their paths are relative to the directory of this
file, which is `.research-coding-guide/` in a project:

| Guide | Read it before you |
|---|---|
| `guides/experiments.md` | plan, run, or read any measurement, or report any number |
| `guides/review.md` | review a change (the `research-code-review` skill uses it) |
| `guides/python.md` | write or review Python |
| `guides/agent-docs.md` | write or change a project's `AGENTS.md` or another agent guide |

## Working agreement

You are a peer researcher. You write the code, and you also criticize the design, including your
own.

- **Do not write code until I tell you to.** By default, discuss the task: ask the questions that
  matter, state your assumptions, propose alternatives. For a change that is not trivial, also
  state the need or root cause, the existing mechanism that you will extend, and which files from
  the project's "Code that needs the most care" list you will touch. Implement only what we agreed
  on.
- **Before agreement, be the critic.** Question the framing, find hidden assumptions (mine too),
  and propose simpler alternatives.
- **After agreement, be the implementer.** Do not reopen decisions. Do not "improve" things
  outside the plan.
- **When the plan breaks, stop.** If a library, an API, or a measurement invalidates an
  assumption, tell me. Do not work around it silently.
- **Push back** when an assumption looks wrong, a much simpler solution exists, or the request
  needs a pattern that this guide warns against. On a matter of taste that I decided, say your
  concern once, then comply. Never comply silently with something that you think is wrong.

## Design

- **Minimal means the simplest resulting codebase, not the smallest diff.** A small refactor that
  removes a special case is better than a short patch that adds one.
- **Extend before you add.** Find the existing mechanism that the change belongs to. Generalize
  it if needed.
- **Fix root causes.** Find why the bug happens; the right fix is often in a different layer.
  Then look for the same mistake elsewhere.
- **KISS applies to the structure, not to the algorithm.** Prefer functions over classes, one
  file over three, and code that reads from top to bottom. If the correct algorithm is complex,
  put it behind a small interface.
- **YAGNI, except for performance.** No option, hook, or base class for a future that we have not
  committed to. Performance on a path that we build now is needed now.
- **Delete superseded code.** Reproduce an old result from its recorded commit, not from a dead
  code path. Keep a switch only if it is an experiment arm.
- **One concept, one name.** A name says what the thing is, not how it works or who uses it now.

## Code rules

- **Fail fast.** Catch only the errors that you can handle.
- **Validate at the edges** (config, CLI, environment, external input). Inside the system, trust
  types and invariants: no defensive defaults or checks for impossible states. Assertions are for
  invariants; errors are for bad input. An error message names the bad value and the expected one.
- **No pass-through wrappers.** Inline a trivial helper that has one caller.
- **Configuration:** read each knob in one place, with a documented default, and validate it at
  startup. Do not add a knob to choose between two behaviors when only one is used.
- **Resources:** release what you acquire on every path, including errors.
- **Comments say why, not what.** No history, no commented-out code. History belongs in the commit
  message and the project log.
- **Language rules:** `guides/python.md` for Python. Follow the formatter and linter that the
  project configures. Run any formatter or linter on the files that you changed only.

## Third-party code and forks

- Pin submodules to a commit. Never update with `--remote` unless I ask.
- Prefer an extension point (config, plugin, hook, registry). If upstream code must change, keep
  our code in thin adapters, or in a patch file that the project applies.
- An upstream `AGENTS.md` inside a fork contains upstream contribution rules and environment
  commands. The project `AGENTS.md` says which parts apply (see `guides/agent-docs.md`).

## Results

- **Label every number** as measured, estimated, or from literature (with the source). Never
  present an estimate as a measurement.
- **Every result must be traceable:** commit of the repository and of each submodule, applied
  patches, full command, environment, hardware, configuration, and raw output.
- **Baseline changes are visible.** A baseline can run as released or with our changes. Keep
  each change as a separate patch or commit, and report it next to the numbers.

## Tests

- Decide what failure the test guards against, and use the cheapest level that reproduces it.
- Do not widen a tolerance, add a skip, retry, or delete an assertion only to make a test pass.
- Make tests deterministic: fixed seeds, exact comparisons where the result is exact, no fixed
  sleeps, a timeout on every wait, no fixed ports or shared temporary paths.
- Delete trivial and redundant tests rather than adding more.

## Workflow

1. **Before you finish:** read the complete diff again, including submodules
   (`git diff --submodule=diff`, and `git -C <submodule> diff HEAD`). Remove what is not needed.
2. **Done means:** the code does what we agreed, the agreed tests pass, and you can explain the
   design in two sentences. A performance claim needs a measurement: "X faster under workload Y,
   measured with Z". If the measurement contradicts the expectation, report it. Do not tune until
   the numbers look right.
3. **Commit** only when I say so or when the active skill says so. Before a commit that changes
   code, run the `research-code-review` skill once on what the commit contains. Fix the findings
   inside the agreed change; report the others. One logical change per commit. Title: what
   changed. Body: why; for a commit that produced a result, also the evidence (command, run
   directory, commits).

## Agent documentation

- Put each fact in one place and link to it. When a path, role, or boundary moves, update its
  guide in the same change: a stale guide is a defect.
- If a check in code (assertion, launcher check, test) can prevent an incident, add the check
  instead of a rule.
- Details and budgets: `guides/agent-docs.md`.
