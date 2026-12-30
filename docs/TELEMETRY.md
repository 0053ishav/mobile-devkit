# Telemetry Specification

**Status: Planned. Off by default pending an explicit product decision and consent flow.**

## Principles
Minimal, transparent, purpose-limited and opt-in. Local core workflows never depend on analytics.

## Candidate events
App version/platform, aggregate feature counts, stable error codes and performance timings. Never collect source, file contents, command arguments, environment values, keystore metadata, device serials or raw logs.

## Consent
Explain categories, purpose, destination and retention before collection. Consent is revocable in settings; no dark patterns. Crash reporting is separate and requires explicit disclosure/consent.

## Governance and tests
Document schema, endpoint, processor and retention before enabling. Review every event for data minimization/re-identification. Test disabled network behaviour, opt-out, redaction, offline mode and schema compatibility.