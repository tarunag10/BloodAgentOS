# BloodAgentOS

**Experimental first milestone, not a full application.** Agent lifecycle kernel. States: 0 queued, 1 running, 2 paused, 3 terminal. Terminal states cannot restart; approval count must satisfy the requirement.

Consumes BloodWorks 0.1.1 at immutable revision `1530f09bf38057655e7bdf5b6d4a698cc35c6191`. [BloodWorks](https://github.com/tarunag10/BloodWorks).

## Run native CLI

Requires Blood 0.0.26, Clang 16+ and Git. Run `blood pkg lock`, `blood pkg fetch`, `blood check`, `blood lint`, `blood test --engine native`, `blood build blood_agent_os.main -o app`, then `printf '0 1 2 2\n' | ./app`. Input is exactly four unsigned decimal fields separated by spaces; output is accept or reject, invalid input exits 2. This command is a small deterministic kernel interface, not a GUI.

## Contract

`transition_allowed(current: u64, target: u64, approvals: u64, required: u64) -> bool`

## Benchmarks

Run `blood bench` on the same pinned toolchain and hardware for repeated results. No measured results have been claimed before CI verification.

## Remaining work

Durable queue, distinct approval identities, cancellation, lease expiry, provider fallback, process isolation, Hermes and OpenCode adapters, UI.

The compiler is pre-alpha. Use reviewed mature external components for security-sensitive networking, credentials and native sandboxing.
