# Contributing

Thanks for improving BloodAgentOS.

## Prerequisites

- Blood toolchain 0.0.28.
- Python 3 for the integration and eval runners.

## Workflow

1. Create a branch.
2. Keep the domain mirrored in `workflow.blood` and `desktop/workflow.blood`.
3. Run from the repository root:

   ```sh
   blood pkg lock
   blood check
   blood lint
   blood test
   blood test --engine native
   blood build blood_agent_os.main -o app
   python3 tests/integration.py
   python3 evals/run.py
   blood bench
   ```

4. Run desktop checks from `desktop/`:

   ```sh
   blood pkg lock
   blood check
   blood lint
   blood test
   blood test --engine native
   ```

## Rules

- `blood lint` must report zero findings.
- Preserve existing error strings: `"queue limit"`, `"invalid job"`, `"capacity exceeded"`.
- Update `tests/cases.json` expected objects whenever the response contract changes.
- Add held-out eval cases for new behaviors without duplicating test fixtures.
- Follow Blood style: `//` comments, one statement per line, `pub` for exports, `priv` for internals.
