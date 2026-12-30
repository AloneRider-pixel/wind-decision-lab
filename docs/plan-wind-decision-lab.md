# Plan: normalise the cutoff

Written by `/plan` on 31 Dec 2026 against `docs/scope-wind-decision-lab.md`.

## Shape

One helper that turns a cutoff string into `HH:MM:SS` or raises `ValueError`, called where the decision time is built. Three tests. No server change, no frontend change.

## Steps

| # | Step | Files | Command that shows it worked |
|---|---|---|---|
| 1 | Add `_cutoff_clock`, validate hour/minute/second ranges, raise with the rule in the message | `backend/analysis.py` | `python3 -m unittest discover -s tests` |
| 2 | Use it in `evaluate` where the decision time is built | `backend/analysis.py` | `curl '/api/analysis?date=2026-01-15&cutoff=9:00'` -> 200 |
| 3 | Three tests: unpadded hour, seconds, nonsense rejected | `tests/test_analysis.py` | the three new tests fail before step 1 and pass after |
| 4 | Record the before and after in the QA transcript | `docs/qa-wind-decision-lab.md` | the table has both states |

## Test plan

| Test | Asserts | What would make it pass while broken | Where |
|---|---|---|---|
| `test_cutoff_accepts_unpadded_hour` | `9:00` gives the same mae as `09:00` | nothing: on the old code this raises, so it cannot pass | local, CI |
| `test_cutoff_accepts_seconds` | `09:00:00` is accepted | if the helper ignored seconds entirely, this would still pass - so the second case checks the value, not just the status | local, CI |
| `test_cutoff_rejects_nonsense` | `77:00`, `09:70`, `nine`, `09` all raise | a helper that raised on everything would pass this and fail the first two | local, CI |

## Rollback

One commit on a branch; delete the branch or revert the commit. No data, no deploy, no migration.

## Blocked

Nothing. The frontend bundle was not built in this clone, so browser QA is out of scope for this change and is named as not covered rather than skipped silently.

## Out of scope

The 09:00 default, the January window, the no-hindsight rule, the conflict rule, and every other route.
