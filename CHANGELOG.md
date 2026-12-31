# Changelog

## v1.0.0 — 2026-12-31

- Completed the BloodAgentOS lifecycle kernel domain with deterministic dispatch and validation limits (4096 jobs/capacity, 1,000,000 approvals/priority).
- Added derived response fields: `queued`, `running`, `paused`, `terminal`, `dispatched`, `blocked_count`, `total_approvals_shortfall`, `capacity_used_pct`, `admitted_ids`.
- Added `state_of` classification helper and wired lifecycle helpers into production planning.
- Expanded unit tests to 17 workflow tests, plus engine and eval tests.
- Expanded the native desktop app with header, description, editable input, Analyze / Load sample / Clear actions, and a full summary panel.
- Added held-out evaluation harness (`evals/`) with 14 cases and a 9000 bps threshold.
- Added `bench_plan` alongside `bench_workflow`.
- Upgraded toolchain to Blood 0.0.28 and refreshed CI pins.
- Added documentation: architecture, contributing, agent notes, examples, license.

## v0.2.0

- Added native desktop prototype and initial workflow JSON contract.
