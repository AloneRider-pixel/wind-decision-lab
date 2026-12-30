# Scope: the cutoff is a time of day, not a server error

Written by `/scope` on 31 Dec 2026, before any code changed. Repo: `wind-decision-lab`, head `9bc3397`.

## Problem

`/api/analysis?cutoff=9:00` answers 400. The cutoff is a time of day, and `9:00` is how a person writes nine o'clock. `09:00:00` also answers 400, because the code appends `:00` to whatever it is given. Both are the API rejecting a correct value.

## What exists

- `backend/analysis.py:7` builds the decision time as `f'{decision_date}T{cutoff}:00'` and parses it with `datetime.fromisoformat`. A cutoff that already carries seconds gets a third `:00` appended; a cutoff without a leading zero is not a valid ISO time.
- `tests/test_analysis.py` covers nine edge cases and none of them is the shape of the cutoff string. The HTTP test covers `77:00` as the one bad case, so "the API rejects bad input" is tested and "the API accepts good input written differently" is not.
- `backend/server.py:16` turns `ValueError` into a 400 and passes the message through, so the fix needs no server change.

## Options

1. **Normalise the cutoff, keep rejecting nonsense.** Parse the string, check it is a time of day, format it back to `HH:MM:SS`. Cost: about ten lines. Rules out: nothing.
2. **Drop the cutoff parameter and derive it.** Not this repo's decision to make; the 09:00 gate is documented as an editable assumption.
3. **Accept anything `fromisoformat` accepts and let `dateutil`-style parsing in.** Adds a dependency to a repo whose README promises no runtime Python dependencies. Rejected.

## What would prove it

Observation: with the change, `cutoff=9:00` and `cutoff=09:00:00` both return 200 with `decisionTime` equal to the same instant as `cutoff=09:00`, and `cutoff=77:00` and `cutoff=nine` still return 400 with a message that names the rule. It lives in `tests/test_analysis.py` as three cases and in `docs/qa-wind-decision-lab.md` as four requests against the running server.

## Not doing

Not touching the January-only window, the no-hindsight rule, the conflict handling, or the 09:00 default. Not adding a timezone parameter.
