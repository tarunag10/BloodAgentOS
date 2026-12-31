# Architecture

## Overview

BloodAgentOS is split into a pure domain layer, a thin CLI adapter, a native desktop mirror, and evaluation fixtures.

```
                +-------------------+
 stdin JSON --->| main.blood (CLI)  |
                +---------+---------+
                          |
                          v
                +-------------------+       +------------------+
                | workflow.blood    |<----->| engine.blood     |
                | Request -> Response|       | transition rules |
                +---------+---------+       +------------------+
                          |
             +------------+------------+
             |                         |
             v                         v
    +----------------+        +------------------+
    | desktop/       |        | evals/eval.blood |
    | mirror domain  |        | held-out scoring |
    +----------------+        +------------------+
```

## Domain model

- `Job { id, state, priority, approvals, minimum }`.
- `Request { jobs, capacity }`.
- `Response { ok, error, dispatch, blocked, queued, running, paused, terminal, dispatched, blocked_count, total_approvals_shortfall, capacity_used_pct, admitted_ids }`.

## Planning algorithm

1. Reject requests with more than 4096 jobs or capacity above 4096 (`queue limit`).
2. Iterate jobs in input order:
   - Reject ID `0`, duplicate IDs, state outside `0..=3`, approvals/minimum above 1,000,000, priority above 1,000,000 (`invalid job`).
   - Classify state via `state_of` and count queued/running/paused/terminal.
   - Accumulate `total_approvals_shortfall` for jobs with `approvals < minimum`.
   - Mark queued jobs with insufficient approvals as blocked.
3. If running jobs exceed capacity, reject (`capacity exceeded`).
4. While running + dispatched + 1 <= capacity, select the queued, non-blocked, non-dispatched job with the highest priority; ties keep input order. Record its ID.
5. Compute `capacity_used_pct = (running + dispatched) * 100 / capacity` (0 when capacity is 0), and `admitted_ids = dispatch`.

The result is deterministic: identical requests produce identical responses.

## Lifecycle transitions

`engine.blood` defines `transition_allowed(current, target, approvals, required)`:

- `0 -> 1` only; `1 -> 2` or `3`; `2 -> 1` or `3`; terminal `3` cannot transition.
- Any transition requires `approvals >= required`.

## CLI behavior

- If trimmed stdin starts with `{`, decode a `Request`, plan, encode a `Response`, exit `0`.
- Malformed JSON exits `2`.
- Otherwise parse four space-separated integers (`state target approvals required`) and print `accept`/`reject` for legacy compatibility.
- I/O errors exit `1`.

## Desktop app

`desktop/main.blood` reuses the mirrored domain and exposes:

- `Msg { Edit(str), Analyze, LoadSample, Clear }`.
- `State { input, status, summary }`.
- `analyze(input)` returning status plus a summary line with queued/running/paused/terminal, dispatched, blocked, shortfall, and capacity percent.
- A `ui.Scene` layout with header, description, editable input field, three actions, and a summary panel.

## Evaluation

`evals/eval.blood` adds `EvalCase`, `EvalReport`, `score_bps`, `threshold_ok`, and `responses_equal`. It reads cases from `std.os.args()[0]` (default `evals/cases.json`), scores `process_json` outputs field-by-field, prints a JSON report, and exits `0` iff `pass_rate_bps >= 9000`.

## Testing and benchmarks

- Unit tests: `workflow_tests.blood` (17 tests), `engine_tests.blood`, `evals/eval_tests.blood`.
- Desktop tests: `desktop/desktop_tests.blood` (8 tests).
- Integration: `tests/integration.py` over `tests/cases.json` plus malformed inputs.
- Benchmarks: `bench_workflow`, `bench_plan`, `bench_kernel`, `bench_desktop_action`.
