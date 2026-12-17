# Experiments and measurements

Read before you plan, run, or read a measurement, and before you report a number.

Adapted from Dynamo `agent-docs/rules` (one-variable, config-engagement, implausible-speedup,
overlap, series-boundaries, comparison-uncertainty, evidence-before-spend) and vLLM
`docs/contributing/agent-workflow.md`.

## One variable per run

Change one independently testable mechanism per candidate, relative to the last good
configuration. Several fields may change together only when the one mechanism needs all of them.

A run that combines changes that were each verified alone is an integration run. Label it so, and
do not use it to give credit to any single change.

## Prove the change engaged

Before you read a number, find evidence that the change reached the running processes: a startup
log line, a marker that the new code path prints once, the knob value in the run metadata.
Applied config and a clean exit are not enough. Record the evidence with the run. Do not report a
number from a run whose change you cannot show engaged.

## Compare only within one series

A series is the set of runs for one direct comparison. Within a series, keep fixed:

- workload: model or application, input data, sizes, number of steps or requests, warm-up and
  cache state, and which part of the run is measured;
- platform: hosts, devices, interconnect and link speeds, NUMA and CPU binding, memory mode,
  frequency and power settings;
- software: compiler, interpreter, libraries, driver, kernel, and the commits of the benchmark
  and the parser;
- metric definitions.

Do not compute gains across series. A result from another series can motivate the next
experiment, but cannot support a claim. If a question needs a different setup, start a new
series and measure its reference again.

## Before you start a series

Before the first run of a new series, have a separate agent review the plan against this file.
Give it the plan, the diff, and the earlier results that motivate the series, not your own
opinion of the plan. It returns approve, revise, or reject, with the strongest objection first.

## Noise floor and repeats

- Once per series, measure the run-to-run spread of one configuration: several runs, or, when a
  run is expensive, many steps inside one run. Derive the smallest effect that you can detect,
  and record it with the series.
- A large effect, well outside the spread, may be concluded from one valid run. Say that it is
  single-run evidence.
- For a decision inside the spread, use paired repeats in alternating order (AB/BA) and analyze
  the paired differences. Add repeats up to a stated maximum. If the result still overlaps,
  report "inconclusive", not "no change".
- After you select the best of several candidates, measure it once more on its own. Selection
  over many candidates inflates the best result.

## Implausible results

Treat a gain that is larger than the change can plausibly give as suspect. Before you accept it,
check: engagement, output correctness against the reference, the amount of work done (bytes
moved, requests served, tokens produced), the number of active devices and processes, and errors
in the logs. Accept the gain only after a reproduction and an explanation of its size. Otherwise
mark it invalid or inconclusive.

## Measurement environment

- Python host-side performance: CPython 3.12 and older can map and unmap a frame-stack chunk on
  calls that cross a chunk boundary (python/cpython#142183), so a measurement can move only
  because a change shifted the stack depth. vLLM requires Python 3.13.13+ or 3.14.4+ for
  performance work. If the project cannot move, say so with the results.
- A profiler or extra timer changes what it measures. Use instrumented runs for attribution only.

## What each run records

Besides what `CORE.md` lists (Results), record the machines and their roles, the engagement
evidence, and the label of each number (measured, estimated, literature).
