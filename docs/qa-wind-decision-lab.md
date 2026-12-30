# QA transcript - wind-decision-lab, local server

Environment: fresh clone at 9bc3397, python3 3.10.12, server started as
`python3 backend/server.py` on 127.0.0.1:8000. Every row below is a curl run against that
server, in this order.

## Before the change (head 9bc3397)

| # | request | status | body |
|---|---|---|---|
| 1 | /api/health | 200 | `{"status": "ok", "actualRows": 1488, "forecastRows": 19272}` |
| 2 | /api/analysis?date=2026-01-15&cutoff=09:00 | 200 | `{"decisionTime": "2026-01-15T09:00:00Z", "deliveryDate": "2026-01-16", "points": [...` |
| 3 | /api/analysis?date=2026-01-31&cutoff=09:00 | 200 | `{"decisionTime": "2026-01-31T09:00:00Z", "deliveryDate": "2026-02-01", "points": [...` |
| 4 | /api/analysis?date=2026-01-15&cutoff=9:00 | 400 | stock HTML error page (BaseHTTPRequestHandler default body) |
| 5 | /api/analysis?date=2026-01-15&cutoff=09:00:00 | 400 | stock HTML error page |
| 6 | /api/analysis?date=2026-02-01 | 400 | stock HTML error page (outside the evaluation scope, correct) |
| 7 | /api/export?date=2026-01-15&cutoff=09:00 | 200 | CSV, header `time,actual,forecast,publishTime,error,conflict`, 3 rows |
| 8 | / | 404 | stock HTML error page - the frontend is not built in this clone, so this row is not evidence of a defect |

Rows 4 and 5 are the defect: `9:00` and `09:00:00` are valid times of day and both were
rejected, because the cutoff was pasted straight into an ISO timestamp.

## After the change (working tree with `_cutoff_clock`)

Same server command, restarted after the edit.

| # | request | status | body |
|---|---|---|---|
| 9 | /api/health | 200 | unchanged |
| 10 | /api/analysis?date=2026-01-15&cutoff=09:00 | 200 | unchanged output, `decisionTime 2026-01-15T09:00:00Z` |
| 11 | /api/analysis?date=2026-01-15&cutoff=9:00 | 200 | same body as row 10 - `decisionTime 2026-01-15T09:00:00Z` |
| 12 | /api/analysis?date=2026-01-15&cutoff=09:00:00 | 200 | same body as row 10 |
| 13 | /api/analysis?date=2026-01-15&cutoff=77:00 | 400 | rejected (hour out of range) |
| 14 | /api/analysis?date=2026-01-15&cutoff=nine | 400 | rejected (not a time of day) |
| 15 | /api/analysis?date=2026-02-01 | 400 | rejected (outside scope, unchanged) |
| 16 | /api/export?date=2026-01-15&cutoff=09:00 | 200 | CSV unchanged |

Test suite after the change: `python3 -m unittest discover -s tests -q` -> `Ran 19 tests ...
OK` (16 before, 3 added).

## Not covered

- The browser UI: the frontend is not built in this clone, so nothing was clicked through.
- The live deployment at https://q7m9v2k4.vercel.app: checked by hand that it answers 200,
  but it runs the old code and this change was not deployed.
