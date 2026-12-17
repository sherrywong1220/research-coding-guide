# Review focus and finding format

Use this file to review a change in a research project, with the `research-code-review` skill or
directly with any coding agent. Read the diff and the code around it. Follow the callers and
callees that the change affects. Do not scan unrelated code. The concerns below show where to
look; not every concern applies to every change.

The project adds its own concerns in the file that its `AGENTS.md` names (usually
`agent_docs/review.md`). Read that file too; where it differs from this one, it wins.

Adapted from Dynamo `.github/review-prompts/runtime.md` (finding format) and the Dynamo and vLLM
`pr-checklist` skills (sections).

## 1. Correctness against the project's invariants

1. The project's `AGENTS.md` lists its invariants (for example: what a reader may observe during
   an update, which state must be cleared after a change). Check each invariant that the change
   can affect.
2. With several threads, processes, or hosts: check the ordering of writes and reads, the
   barriers, and what happens when one participant fails, is slow, or restarts.
3. Check the error paths and early exits, not only the normal path.

## 2. Experiment validity

Rules: `guides/experiments.md`.

4. Every arm of a comparison gets the same settings, except the variable under test. Look for a
   knob, flag, binding, or environment variable that only one arm receives.
5. A change to a baseline is a separate patch or commit, and the results report it. If a change
   makes a baseline slower, ask the author to confirm that it is intended.
6. A new knob reaches the running process: the launcher passes it, and the run records it.
7. Results stay traceable: the change does not break the recording of commits, commands,
   environment, or raw output.

## 3. Lifecycle and resources

8. Every path, including errors, releases what it acquires: threads, processes, mappings, file
   handles, registered or pinned memory, lock files, kernel objects. A killed process must not
   leave state that makes later runs hang or misbehave.
9. Shared devices and regions: a run cannot overwrite a region that another live run, process,
   or host owns.

## 4. Code rules

10. The rules in `CORE.md` (Design, Code rules) and the language guide (`guides/python.md`).

## 5. Tests

11. A changed test exercises the new path, not a fallback.
12. Report any widened tolerance, new skip, retry, or deleted assertion that a real change in
    behavior does not explain.
13. Tests do not depend on fixed sleeps, fixed ports, fixed temporary paths, or test order.

## 6. Diff hygiene

14. Report changes that are not related to the purpose of the change, commented-out code,
    comments that tell history, and helpers with one trivial caller.
15. In a fork or submodule, our code stays in adapters or patch files. Report project logic that
    spreads into upstream core files.

## Reporting findings

- Report only defects that the change introduces, that you are confident about, and that can be
  acted on. Give one finding for each root cause.
- For each finding, give the file and lines, the condition that triggers it, the concrete
  consequence, and the smallest correction. Check any code that you propose.
- These are not findings: style preferences, possible failures that you cannot show, problems that
  existed before the change, and "a test is missing" without an identified defect.
- Put problems that existed before the change in a separate section, "Noticed, not caused by this
  change". Do not fix them.
- Put questions that only the author can answer, and suspected regressions that need a
  measurement, in a section "Questions for the author".
- If no defect qualifies, write "No new findings". This does not mean that the change is correct.
