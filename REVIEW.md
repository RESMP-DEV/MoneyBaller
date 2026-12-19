<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/MoneyBaller

## What matters

- MoneyBaller is a Python project in `src/` that scouts GitHub for undervalued Python developers the way Moneyball scouts players; a change keeps that one purpose.
- `requirements.txt` is the dependency list and `src/` is the only package; the README names no test suite and no build step.

## Blocking

- A change that removes `requirements.txt` or the `src/` package, or leaves an import that `requirements.txt` does not provide.
- A change that adds a file the README never describes, without a pull request body sentence saying what it is for.

## Accepted

- Do not flag the repository for its size or its missing test suite; the README describes a scouting tool and names no tests.

## Severity calibration

- **critical:** A GitHub credential or private data leaking.
- **high:** The scouting run no longer produces a ranking.
- **medium:** A missing dependency entry or a missing README note.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- The README names no test command: the pull request body states the command run and its exit code.
