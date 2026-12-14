# goal-contract

[![license: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

The contract format for goal-driven agent work.

**If a separate evaluator can't grade it, it doesn't get dispatched.**

A goal is not a wish. It is a verifiable contract: exact files, exact
expectations, a safety hook, and an escalation rule that distinguishes
"broken" from "not yet verified". This repo carries the template and the
tests a contract must pass before any work starts.

## The template

```text
/goal <one sentence — what ships, no adjectives>

Files (exact paths — every file the work may touch):
  - <path to create or modify>
  - <path>

Verify (deterministic; each line runnable as written):
  - <command>   → expect <exact count | substring | exit_code:N>
  - <command>   → expect <exact count | substring | exit_code:N>

Safety hook:
  - <highest-blast-radius check runs FIRST> (e.g. full test suite, show output)

Non-goals:
  - <files, routes, keys, formatting that must NOT change>

Escalation:
  - verify runs and fails → FAIL: fix and re-run, do not expand scope
  - verify cannot run    → INFRA: report, make no edits
```

## How a contract travels

```mermaid
flowchart LR
    C["write the contract<br/>goal · files · verifyCmds<br/>safety hook · non-goals"]:::goal --> T{"six tests<br/>separable · no adjectives<br/>satisfiable · baseline<br/>absence-safe · deterministic"}:::lens
    T -->|pass| J["goal.json<br/>the machine form"]:::neutral
    T -->|fail| C
    J --> G["goal-guardian<br/>runs the gates"]:::worker
    G -->|exit 0| P["PASS<br/>+ verdict_hash"]:::ok
    G -->|exit 1| F["FAIL<br/>fix the code"]:::fail
    G -->|exit 2| I["INFRA<br/>re-run the gates — zero code edits"]:::infra

    classDef goal fill:#4f46e5,stroke:#4338ca,color:#fff
    classDef lens fill:#d97706,stroke:#b45309,color:#fff
    classDef worker fill:#2563eb,stroke:#1d4ed8,color:#fff
    classDef ok fill:#16a34a,stroke:#15803d,color:#fff
    classDef fail fill:#dc2626,stroke:#b91c1c,color:#fff
    classDef infra fill:#ea580c,stroke:#c2410c,color:#fff
    classDef neutral fill:#e2e8f0,stroke:#94a3b8,color:#0f172a

    linkStyle default stroke:#64748b,stroke-width:1.5px
    linkStyle 1 stroke:#16a34a,stroke-width:2px
    linkStyle 2 stroke:#dc2626,stroke-width:2px
    linkStyle 4 stroke:#16a34a,stroke-width:2px
    linkStyle 5 stroke:#dc2626,stroke-width:2px
    linkStyle 6 stroke:#ea580c,stroke-width:2px
```

## The six tests a contract must pass before dispatch

1. **Separable.** A different process, given only the contract, can run the
   Verify lines and grade the done-state. If grading requires reading the
   worker's own summary, the contract is incomplete.
2. **No adjectives.** "Better", "clean", "modern" are not verifiable.
   Name counts, routes, output strings, exit codes.
3. **Satisfiable.** Mentally execute every Verify line under the contract's
   own rules. A check that requires what the Non-goals forbid is a
   self-contradiction — only a rule-breaking worker could pass it.
4. **Baseline on the current tree.** A count-based expectation must be
   produced by running the exact command at pre-state, never from memory
   of a diff. Re-verify the baseline the moment the tree moves.
5. **Absence checks tolerate exit 1.** `grep -c` prints `0` and exits `1`
   when the pattern is absent — the desired outcome. Write
   `[ "$(grep -c PATTERN file)" = "0" ]`, never a bare `grep -c` chained
   with `&&`.
6. **Deterministic.** No timestamps, no network-dependent expectations.
   Same gates on the same tree must reproduce the same verdict — that is
   what makes a verdict hash checkable later.

## The machine form

The template maps to a JSON contract that
[goal-guardian](https://github.com/Latvilainen/goal-guardian) executes
directly:

```json
{
  "name": "usage-endpoint",
  "cwd": "/repo",
  "timeout_s": 300,
  "verifyCmds": [
    {"cmd": "pytest tests/test_usage.py -q", "expect": "exit_code:0"},
    {"cmd": "grep -c '\"/usage\"' app/api.py", "expect": "1"}
  ]
}
```

`expect` semantics: `exit_code:N` compares the process exit code; any other
string is a substring match against combined stdout+stderr. Missing
`expect` defaults to `exit_code:0`.

## Use it

1. **Write the contract** from the template above — the contract is the
   spec the work is dispatched against.
2. **Put the Verify lines in the machine form** (`goal.json`) — the same
   commands and expects, nothing added at hand-off.
3. **Hand the JSON to
   [goal-guardian](https://github.com/Latvilainen/goal-guardian)** — it
   runs the gates as a separate process and emits the verdict hash.
   Exit `0` pass · `1` code failure · `2` infra failure.

Harness-agnostic: the contract is plain text and JSON — no framework, no
dependencies. Any agent loop that can run the Verify commands works
(Claude Code, a cron script, CI, your own runner).

## Filled example

See [`examples/health-endpoint.md`](examples/health-endpoint.md) — a
contract for a small feature, with every Verify line and its expected
output spelled out. The app it targets is fictional; the contract shape is
the point.

## The two failure classes

Every verification outcome lands in exactly one:

- **Code failure** — the gates ran and named defects. Fix the code.
- **Infrastructure failure** — the gates could not run (timeout, missing
  interpreter, dead provider). Re-run the deterministic gates against the
  same tree. **Zero code edits.** Mixing these up is how working code gets
  "fixed" into broken code.

goal-guardian encodes the split in exit codes: `1` = code failure,
`2` = infrastructure.

---

**Part of the loop:** [goal-guardian](https://github.com/Latvilainen/goal-guardian) — executes these contracts and hashes the verdict · [demo-ledger](https://github.com/Latvilainen/demo-ledger) — where each run's row lands · [delm](https://github.com/Latvilainen/delm) — the engine that runs the waves.

## License

Apache-2.0. See [LICENSE](LICENSE).
