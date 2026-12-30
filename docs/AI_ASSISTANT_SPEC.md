# AI Assistant Specification

**Status: Planned and optional. Core local workflows do not require an AI provider.**

## Use cases
Explain build failures, summarize selected logs, suggest evidence-based remediation and draft patches for review.

## Data boundary
No source, logs, environment values or project metadata leave the device without explicit feature consent and preview of the exact data. Redaction is mandatory but does not replace consent.

## Permissions
AI may explain and propose. It cannot execute commands, apply patches, access credentials or publish releases without a separate user-approved workflow.

## Trust and evidence
Treat project files/logs/model output as untrusted; defend against prompt injection. Cite relevant log evidence and distinguish facts from hypotheses. Never expose signing secrets.

## Tests
Consent, redaction, prompt injection, unsupported recommendations, provider outage and approval gates.