# BloodAgentOS

Status: **complete v1.0.0**.

BloodAgentOS is a native [Blood](https://github.com/anomalyco/blood) JSON CLI and desktop application that implements an agent lifecycle kernel. It validates a job queue, classifies job states, enforces approval minimums and capacity, and returns a deterministic dispatch plan with derived summary metrics.

## Capabilities

- Validates job queues up to 4096 jobs and capacity up to 4096.
- Classifies states: `0` queued, `1` running, `2` paused, `3` terminal.
- Rejects blank IDs (`0`), duplicate IDs, unknown states, and out-of-range priority/approval values.
- Terminal jobs cannot restart; approval counts must satisfy each job's minimum.
- Deterministic dispatch rule: among eligible queued jobs (state `0` and `approvals >= minimum`), pick highest priority first, breaking ties by input order, until capacity is filled. Already-running jobs consume capacity.
- Returns derived fields: per-state counts, `dispatched`, `blocked_count`, `total_approvals_shortfall`, `capacity_used_pct`, and ordered `admitted_ids`.
- For malformed JSON the CLI exits `2`; I/O failures exit `1`; valid requests exit `0`, including domain rejections (`ok: false`).

## JSON contract

Request:

```json
{
  "capacity": 2,
  "jobs": [
    {"id": 1, "state": 1, "priority": 0, "approvals": 0, "minimum": 0},
    {"id": 2, "state": 0, "priority": 1, "approvals": 1, "minimum": 1},
    {"id": 3, "state": 0, "priority": 4, "approvals": 1, "minimum": 1},
    {"id": 4, "state": 0, "priority": 9, "approvals": 0, "minimum": 1}
  ]
}
```

Response:

```json
{
  "ok": true,
  "error": "",
  "dispatch": [3],
  "blocked": [4],
  "queued": 3,
  "running": 1,
  "paused": 0,
  "terminal": 0,
  "dispatched": 1,
  "blocked_count": 1,
  "total_approvals_shortfall": 1,
  "capacity_used_pct": 100,
  "admitted_ids": [3]
}
```

On validation failure the CLI returns `ok: false` with the existing error strings `"queue limit"`, `"invalid job"`, or `"capacity exceeded"`, and zeroed derived fields.

Legacy positional input is also supported: `state target approvals required` prints `accept` or `reject`.

## Limits

| Field | Limit |
| --- | --- |
| jobs per request | 4096 |
| capacity | 4096 |
| approvals / minimum | 1,000,000 |
| priority | 1,000,000 |
| ID | positive integer (0 is blank) |

## Commands

```sh
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build blood_agent_os.main -o app
python3 tests/integration.py
blood bench
python3 evals/run.py
```

Desktop:

```sh
cd desktop
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
```

## Desktop app

`desktop/` is a native Blood UI app (`agent_desktop`) mirroring the lifecycle kernel. It provides a header, description, editable JSON field, **Analyze / Load sample / Clear** buttons, and a summary panel showing the status line plus queued, running, paused, terminal, dispatched, blocked, shortfall and capacity percentage. `Msg` includes `Edit`, `Analyze`, `LoadSample`, and `Clear`.

## Architecture

- `workflow.blood` — domain structs, validation, dispatch planning, derived metrics, JSON helpers, benchmarks.
- `engine.blood` — lifecycle transition rules and approval fit helper.
- `main.blood` — JSON CLI and legacy positional interface.
- `workflow_tests.blood`, `engine_tests.blood` — unit tests.
- `desktop/` — desktop app mirroring the domain with its own tests.
- `evals/` — held-out evaluation harness.
- `tests/` — black-box JSON fixtures and integration runner.
- `docs/ARCHITECTURE.md` — deeper design notes.

## Evaluation method

`evals/cases.json` holds 14 held-out cases with exact expected responses. `evals/eval.blood` runs `process_json` on each input, compares every response field via `responses_equal`, and prints a JSON report `{total, passed, failed, pass_rate_bps, failed_ids}`. It exits `0` only when `pass_rate_bps >= 9000` (90%). `python3 evals/run.py` builds `evals/eval_app`, runs it against the cases, and asserts the threshold.

## Honest limitations

- Dispatch is greedy and single-pass; it does not optimize global priority over multiple planning rounds.
- `total_approvals_shortfall` sums deficits across all jobs regardless of state.
- IDs are numeric; there is no string identifier or job metadata support.
- The desktop app renders a single editable text field rather than a structured table.
- Capacity and thresholds are compile-time constants rather than runtime configuration.
- Legacy positional input remains for backward compatibility only.

## Blood fleet

Part of the [BloodWorks](https://github.com/tarunag10/BloodWorks) Blood fleet — hub README, [catalog](https://github.com/tarunag10/BloodWorks/blob/main/catalog.json) and the generated [verification ledger](https://github.com/tarunag10/BloodWorks/blob/main/docs/FLEET_VERIFICATION.md).

<details>
<summary>All 30 Blood repositories</summary>

- [BloodWorks](https://github.com/tarunag10/BloodWorks) — hub: catalog, ledger, shared packages
- [Blood-AI-Switchboard](https://github.com/tarunag10/Blood-AI-Switchboard)
- [BloodAPI](https://github.com/tarunag10/BloodAPI)
- [BloodAgentOS](https://github.com/tarunag10/BloodAgentOS)
- [BloodBenchmark](https://github.com/tarunag10/BloodBenchmark)
- [BloodBrowser](https://github.com/tarunag10/BloodBrowser)
- [BloodBuild](https://github.com/tarunag10/BloodBuild)
- [BloodCache](https://github.com/tarunag10/BloodCache)
- [BloodCode](https://github.com/tarunag10/BloodCode)
- [BloodContextForge](https://github.com/tarunag10/BloodContextForge)
- [BloodContract](https://github.com/tarunag10/BloodContract)
- [BloodDB](https://github.com/tarunag10/BloodDB)
- [BloodDeploy](https://github.com/tarunag10/BloodDeploy)
- [BloodDocument](https://github.com/tarunag10/BloodDocument)
- [BloodDrive](https://github.com/tarunag10/BloodDrive)
- [BloodEvidence](https://github.com/tarunag10/BloodEvidence)
- [BloodFlow](https://github.com/tarunag10/BloodFlow)
- [BloodGit](https://github.com/tarunag10/BloodGit)
- [BloodInference](https://github.com/tarunag10/BloodInference)
- [BloodLegalLint](https://github.com/tarunag10/BloodLegalLint)
- [BloodObserve](https://github.com/tarunag10/BloodObserve)
- [BloodQueue](https://github.com/tarunag10/BloodQueue)
- [BloodReason](https://github.com/tarunag10/BloodReason)
- [BloodRegulatory](https://github.com/tarunag10/BloodRegulatory)
- [BloodResearch](https://github.com/tarunag10/BloodResearch)
- [BloodStudio](https://github.com/tarunag10/BloodStudio)
- [BloodTerminal](https://github.com/tarunag10/BloodTerminal)
- [BloodTest](https://github.com/tarunag10/BloodTest)
- [BloodTransaction](https://github.com/tarunag10/BloodTransaction)
- [BloodVector](https://github.com/tarunag10/BloodVector)

</details>

## License

MIT — Copyright (c) 2026 Tarun Agarwal.
