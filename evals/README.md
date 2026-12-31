# Evaluation methodology

BloodAgentOS evals are held-out black-box fixtures that exercise the JSON contract through the real `process_json` entry point.

## Method

1. `evals/cases.json` contains 14 cases, each with an `id`, a JSON-encoded request string `input`, and the exact `expected` response object.
2. `evals/eval.blood` parses the cases file, runs `blood_agent_os.process_json` on each input, decodes the result, and compares every response field (core fields, counts, shortfall, capacity percentage, and admitted IDs) with `responses_equal`.
3. Each match increments `passed`; mismatches are recorded by case ID in `failed_ids`.
4. `pass_rate_bps` is the pass rate in basis points, rounded to the nearest basis point (`passed * 10000 / total`, half-up).
5. The scorer exits `0` only when `pass_rate_bps >= 9000` (90%), otherwise `1`.

## Running

```sh
python3 evals/run.py
```

The runner builds `blood_agent_os.eval_app.main` into `evals/eval_app`, invokes it with `evals/cases.json` (or a path passed as the first argument), parses the JSON report, and asserts both the threshold and that `failed_ids` is empty.

## Coverage

Held-out cases cover priority ties, paused/terminal skipping, full and zero capacity, multi-job approval shortfalls, approval/minimum/priority bounds, capacity bound, invalid state, duplicate and blank IDs, running capacity overflow, and a mixed-state queue. They intentionally avoid duplicating the exact inputs in `tests/cases.json`.
