---
name: sigmaos-survey-maintenance
description: "Maintain SigmaOS-survey (sigmaos): Maintain SigmaOS-survey implementation, tests, security, and SigmaOS fleet parity."
---

# SigmaOS-survey Maintenance & Parity Skill

Use this skill whenever modifying `SigmaOS-survey` code, manifests, tests, or documentation.

## 1. Current Component Status (Observed)

- **Component:** `SigmaOS-survey` · **Version:** `0.1.0` · **Category:** `sigmaos` · **Maturity:** `Unspecified`
- **Primary Language:** `Shell` · **Source Files:** 1 (76 non-empty LOC) · **Dedicated Test Files:** 0
- **Rust Safety Guard (`#![forbid(unsafe_code)]`):** N/A
- **Provides:** None declared
- **Depends On:** None declared
- **Test Evidence:** See STATUS.md and local cargo/shell checks
- **Next Milestone:** Maintain test parity and close open competitor gaps

## 2. Source of Truth

- `COMPONENT.toml`: component contract (`provides`, `depends_on`), version, and maturity.
- `STATUS.md` & `wiki/`: current working status, connections, and dated roadmap.
- `tools-sigmaos.sh`: fleet interconnect hook.
- Key source files: `src/app.d.ts`, `src/app.html`, `src/hooks.server.ts`, `src/lib/assets/logo/soo-logo-dark.svg`, `src/lib/assets/logo/soo-logo-light.svg`, `src/lib/assets/soo-logo.png`, `src/lib/assets/soo-logo.svg`, `src/lib/auth-client.ts`, `src/lib/components/auth/AuthCard.svelte`, `src/lib/components/brand/Logo.svelte`, `src/lib/components/brand/year/2026.svelte`, `src/lib/components/dialogs/WhyNeedAccount.svelte`

## 3. Domain Rules & Open-Source OS Parity (CLI Utilities, Coreutils, Developer Tools & Libraries)

- **Competitor Parity Benchmarks (Internal Reference Only):** GNU/BSD coreutils, ripgrep/fd (zero-alloc streaming), git/Jujutsu, cargo-nextest, POSIX/SUSv4.
- **SigmaOS Core Mandates:**
  - **No Demo & No Stub:** ship real, tested code; never leave `todo!()` or dummy outputs.
  - **SigmaOS Identity Only:** never leak upstream/external project names into shipped code, comments, or UI. Maintain `GPL-3.0-or-later`.
  - **SOLID, GRASP & Systems Discipline:** Single Responsibility, Interface Segregation, Separation of Mechanism & Policy, Fail-Fast, Secure Defaults, DRY/KISS/YAGNI.
  - **Git & Security Hygiene:** single `main` branch (feature branches only for isolated tests, merged after passing), zero hardcoded secrets, no stale tags/releases.
- **Domain-Specific Rules:**
  - Provide fast startup, deterministic exit codes, clean stdin/stdout/stderr separation, and `--json` output where applicable.
  - Stream large inputs incrementally without unbounded memory allocation.
  - Keep library logic (`src/lib.rs`) decoupled from CLI argument parsing (`src/main.rs`).
  - Test valid flags, invalid arguments, stdin/stdout pipes, and non-zero failure paths using AAA + FIRST.

## 4. Known Gaps & Competitor Parity Checklist

- [ ] Ensure `tests/` CLI integration tests cover `--help`, invalid flags, and edge cases.
- [ ] Keep `README.md`, `STATUS.md`, and `wiki/` aligned with implemented flags only.

## 5. Mandatory Verification Gate

Run these checks before committing or marking any change done (never report a check as passing unless run on the final tree):

```sh
bash -n *.sh 2>/dev/null || true
```

When `[contract]` (`provides` or `depends_on`) changes, also run `make verify` in `SigmaOS`.
