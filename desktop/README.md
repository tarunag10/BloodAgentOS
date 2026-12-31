# BloodAgentOS native desktop

Agent lifecycle dashboard for BloodAgentOS. The app mirrors the root Blood kernel (same validation, dispatch rule, and derived fields) using the native `ui` package.

```sh
cd desktop
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
```

Features:

- Header and description.
- Editable job queue JSON field.
- **Analyze**, **Load sample**, and **Clear** actions.
- Summary panel with status line plus queued, running, paused, terminal, dispatched, blocked, shortfall, and capacity percentage.

`Msg` variants: `Edit(str)`, `Analyze`, `LoadSample`, `Clear`. Tests in `desktop_tests.blood` cover initial state, Edit, the Analyze happy path, sample loading, malformed input, validation errors, and Clear.
