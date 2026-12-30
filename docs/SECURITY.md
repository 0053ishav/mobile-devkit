# Security and privacy

## 1. Security objectives

Protect source projects, signing keys, environment secrets, device data and user-controlled files. Prevent untrusted project content from becoming arbitrary native command execution.

## 2. Trust boundaries

- Desktop UI to Rust command boundary.
- Rust process supervisor to external executables.
- Project files and scripts, which may be untrusted.
- Local credential store.
- Optional external AI/cloud services.
- Connected Android devices.

## 3. Secrets

- Store secrets in Windows Credential Manager or DPAPI-protected storage.
- SQLite contains credential references only.
- Never write passwords to logs, crash reports, telemetry or diagnostic bundles.
- Mask values in UI by default.
- Do not pass secrets through command-line arguments where process listings may expose them.
- Prefer short-lived environment injection where required by Gradle.
- Exclude keystores, `.env` files and credential exports from Git.

## 4. Process execution

- No unrestricted shell command API exposed to frontend.
- Use allowlisted executable adapters and argument arrays.
- Validate working directory and paths.
- Avoid `cmd.exe /c` or PowerShell string interpolation for routine tool invocation.
- Scripts are opt-in and display the exact action before execution.
- Treat project scripts and Gradle build logic as executable code. Warn users that building an untrusted project can execute project-controlled code.
- Do not run builds with elevated privileges.
- Restrict environment inheritance and redact known secret values.

## 5. Filesystem safety

- Resolve and validate paths.
- Avoid following unexpected symlinks/reparse points for sensitive operations.
- Never overwrite files without a clear preview and confirmation.
- Prebuild and environment edits require diff/backup guidance.
- Deleting artifacts must not delete source project data.
- Keep application-owned data under a dedicated user data directory.

## 6. Network and privacy

- Core local functionality must not require network access except downloads/dependency resolution performed by underlying tools.
- No project source uploads by default.
- Telemetry is opt-in, documented and minimal.
- AI analysis requires explicit consent and a preview of data to be sent.
- Redact secrets and personal paths where possible.
- Cloud sync must exclude source code, keystores and secret values by default.

## 7. Signing key safety

- Never auto-generate a replacement for an existing key.
- Warn about Play upload-key continuity.
- Provide backup guidance and certificate fingerprint display.
- Do not claim a key is backed up unless a verified backup exists.
- Avoid automatic key rotation.
- Signing profiles should reference protected credentials.

## 8. Updates and supply chain

- Sign Windows installers and update artifacts.
- Verify update signatures before installation.
- Pin or verify downloaded tool checksums.
- Keep dependency inventory and license notices.
- Use least-privilege Tauri capabilities.
- Review plugins and sidecars before inclusion.

## 9. Incident response

Provide a documented process for reporting vulnerabilities, triaging severity, issuing patched releases and notifying affected users. Do not publish exploit details before a fix is available.