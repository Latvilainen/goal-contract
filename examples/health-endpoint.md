# Example contract — add a health endpoint

Illustrative contract for a fictional Python app. The paths and commands
refer to that app; the shape and the verification discipline are the point.

```text
/goal Add GET /health to the users service returning JSON {"status":"ok"}
      with HTTP 200 and no database access.

Files:
  - app/api.py            (add the route only)
  - tests/test_health.py  (new file: 2 tests)
  - README.md             (add the endpoint to the API table)

Verify:
  - pytest tests/test_health.py -q                        → expect "2 passed"
  - pytest -q                                             → expect "exit_code:0"
  - grep -c '"/health"' app/api.py                        → expect "1"
  - curl -s -o /dev/null -w "%{http_code}" localhost:8000/health → expect "200"
  - curl -s localhost:8000/health                         → expect '{"status":"ok"}'

Safety hook:
  - Run the full test suite first and show the output; if the baseline is
    red, report INFRA and make no edits.

Non-goals:
  - No changes outside the three declared files.
  - No database imports in app/api.py (the endpoint must not touch the DB).
  - No changes to existing routes or response shapes.

Escalation:
  - A Verify line runs and fails → FAIL: fix and re-run the full battery.
  - A Verify line cannot run (server down, missing dep) → INFRA: report
    exactly which line blocked and why; make no edits.
```

## Why the lines are written this way

- **`pytest tests/test_health.py -q → "2 passed"`** — a count with a
  substring anchor. "Tests pass" alone is ambiguous: zero tests collected
  also exits 0.
- **`grep -c '"/health"' app/api.py → "1"`** — pins that the route
  appears exactly once. The pattern is quoted for the double quote so it
  matches the literal route registration.
- **`curl → "200"` and `curl → '{"status":"ok"}'`** — the observable
  behavior, not an implementation detail. Both are deterministic; neither
  depends on time or external state.
- **The safety hook runs first** — if the baseline suite is already red,
  every downstream expectation is meaningless. Report INFRA, touch nothing.
- **Non-goals name the DB explicitly** — "health must not touch the
  database" is otherwise unverifiable by the lines above; the constraint
  belongs where a reviewer will see it.

## Machine form

```json
{
  "name": "health-endpoint",
  "cwd": "/repo",
  "timeout_s": 120,
  "verifyCmds": [
    {"cmd": "pytest tests/test_health.py -q", "expect": "2 passed"},
    {"cmd": "pytest -q", "expect": "exit_code:0"},
    {"cmd": "grep -c '\"/health\"' app/api.py", "expect": "1"},
    {"cmd": "curl -s -o /dev/null -w '%{http_code}' localhost:8000/health", "expect": "200"},
    {"cmd": "curl -s localhost:8000/health", "expect": "{\"status\":\"ok\"}"}
  ]
}
```

Run it with the independent guardian (from a
[goal-guardian](https://github.com/Latvilainen/goal-guardian) checkout):

```bash
python3 scripts/wave_guardian.py --goals /path/to/health-endpoint.json
```

The verdict line carries a `verdict_hash` that covers only the gate
results — quote it in the closeout, re-check it later with
`--verify <hash>`.

Against the fictional app the guardian exits `2` with
`GUARDIAN-INFRA-ERROR` — the `cwd` does not exist, so no gate could run.
That is the infrastructure class working as designed: a gate that never
ran is not a failure of the code, and it never mints a pass.
