# Python

Read before you write or review Python. Adapted from Dynamo `.ai/python-guidelines.md` and
`.ai/pytest-guidelines.md`, and vLLM `docs/contributing/agent-workflow.md` and `tests/AGENTS.md`.

## Environment

- Use the project environment that its `AGENTS.md` names. Never install packages into an
  environment that experiments use without asking.
- Run Python as `python -m <tool>` (for example `python -m pytest`), so that the environment's
  tool is used.

## Critical rules

- **No silent second mode.** No `try/except ImportError` that creates a second mode without the
  dependency. Exceptions: an optional backend that may not be installed (fall back to `None` and
  fail clearly where it is used), a test module that skips itself when an optional package is
  missing, and standard-library version differences.
- **Fail fast.** No `except Exception: pass`. No bare `except:` (it also catches
  `KeyboardInterrupt` and `SystemExit`).
- **No defensive `getattr(obj, "attr", default)`** when the type is known and the attribute is part
  of it. Use `obj.attr`, so a broken contract fails loudly.

## Look for in review

- Mutable default arguments (`def f(x=[])`). Use `None` and create the object inside.
- A loop that adds to or removes from the collection that it iterates over.
- Lambdas or inner functions in a loop that read the loop variable without binding it
  (`lambda i=i: ...`).

## Style

- If the project configures no formatter or linter, use `ruff format` and `ruff check`.
- After an edit, check that the file parses: `python -m compileall -q <files>`.
- Type hints on public functions.
- A docstring on an optimized implementation of simple logic states the shapes, dtypes, and
  assumptions.

## Performance

- For host-side performance work, check the interpreter version first (see
  `guides/experiments.md`, Measurement environment).
- Build lookup tables and plans once at initialization, not per call.

## Tests (pytest)

- Run one test first, then its file: `python -m pytest path/test_x.py::test_name -q`. Leave full
  sweeps to the end.
- Use `tmp_path` for files, not the repository tree.
- Reuse existing fixtures and `conftest.py`. Do not copy setup code between test files.
