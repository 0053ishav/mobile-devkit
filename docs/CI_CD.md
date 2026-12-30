# CI/CD

**Status: Planned; establish with the first implementation.**

## Pull request checks
Formatting/lint, TypeScript typecheck, Rust clippy/tests, unit and contract tests, Windows integration tests for process/filesystem behaviour, dependency/license checks, package smoke test and documentation validation.

## Release pipeline
Build signed release artifacts in protected workflows, generate checksums/provenance, attach release notes and publish only after approval.

## Secrets
Use protected GitHub Actions environments and least-privilege credentials. Never commit release secrets or expose them in logs/artifacts. Rotate after exposure.

## Matrix and policy
Test supported Windows/toolchain combinations from COMPATIBILITY_MATRIX.md. Cache dependencies safely, never signing material. Required checks must pass before merge; flaky tests are tracked and fixed rather than silently skipped.