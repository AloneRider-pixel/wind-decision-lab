# QA transcript - wind-decision-lab, local server

Environment: fresh clone at 9bc3397, python3 3.10.12, server started as 'python3 backend/server.py' on 127.0.0.1:8000

| # | what | request | status | evidence |
|---|---|---|---|---|
| 1 | /api/health | GET | 200 | {"status": "ok", "actualRows": 1488, "forecastRows": 19272} |
| 2 | /api/analysis?date=2026-01-15&cutoff=09:00 | GET | 200 | {"decisionTime": "2026-01-15T09:00:00Z", "deliveryDate": "2026-01-16", "points": [{"time": "2026-01-16T00:00:00Z", "actual": 7335.5, "foreca |
| 3 | /api/analysis?date=2026-01-31&cutoff=09:00 | GET | 200 | {"decisionTime": "2026-01-31T09:00:00Z", "deliveryDate": "2026-02-01", "points": [{"time": "2026-02-01T00:00:00Z", "actual": 8593.0, "foreca |
| 4 | /api/analysis?date=2026-01-15&cutoff=9:00 | GET | 400 | <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"        "http://www.w3.org/TR/html4/strict.dtd"><html>    <head>        <meta http-equiv="C |
| 5 | /api/analysis?date=2026-02-01 | GET | 400 | <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"        "http://www.w3.org/TR/html4/strict.dtd"><html>    <head>        <meta http-equiv="C |
| 6 | /api/export?date=2026-01-15&cutoff=09:00 | GET | 200 | time,actual,forecast,publishTime,error,conflict
2026-01-16T00:00:00Z,7335.5,7398,2026-01-15T07:30:00Z,62.5,False
2026-01-16T01:00:00Z,7084.0 |
| 7 | / | GET | 404 | <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"        "http://www.w3.org/TR/html4/strict.dtd"><html>    <head>        <meta http-equiv="C |
