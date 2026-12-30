# Signing Specification

## Goals
Protect signing credentials, preserve key continuity and make signing state verifiable.

## Supported operations
- Create a new keystore after explicit confirmation.
- Import an existing keystore.
- Register signing aliases and metadata.
- Create named signing profiles referencing protected credentials.
- Inspect certificate fingerprints and verify produced artifact signatures.
- Export or back up only through a deliberate, clearly warned workflow.

## Secret storage
Store passwords and secret material in Windows Credential Manager or DPAPI-protected storage. SQLite stores opaque references and non-secret metadata only. Never return secret values to the frontend, logs, telemetry or crash reports. Never pass passwords as command-line arguments.

## Lifecycle
Show keystore path, alias, certificate subject/fingerprints, creation/expiry metadata when available and last verification status. Do not claim a backup exists unless it was verified. Do not overwrite, rotate or replace a key automatically.

## Build integration
Resolve credentials only at the signing boundary and inject them using the safest supported mechanism. Preview which profile will be used. Validate application ID and expected signing certificate where possible.

## Recovery
Explain that losing a signing key may permanently affect update continuity. Provide backup reminders and verify backup readability without copying secrets into application storage.

## Tests and acceptance
Test import/generation, wrong password, missing alias, revoked credential reference, OS credential-store failure, signature mismatch, redaction and app restart. Assert that plaintext secrets never appear in SQLite, logs or command-line arguments.
