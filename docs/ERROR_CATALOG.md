# Error Catalog

**Status: Draft — codes are stable identifiers; exact wording may evolve.**

## Contract
Errors use a stable machine-readable code, safe user-facing summary, optional structured details, remediation hints and a correlation/job ID. Never expose secrets or raw environment values.

| Code | Meaning | Typical cause | Recommended action |
|---|---|---|---|
| `PROJECT_NOT_FOUND` | Project directory unavailable | Moved/deleted directory | Re-select or relink project |
| `PROJECT_INVALID` | Project cannot be identified | Missing/invalid manifest | Check package.json and project structure |
| `PROJECT_UNTRUSTED` | Project execution requires trust decision | Build may run project-controlled scripts | Review source and explicitly approve |
| `TOOL_NOT_FOUND` | Required executable missing | PATH/custom path incorrect | Install from official source or configure path |
| `TOOL_VERSION_UNSUPPORTED` | Detected version outside tested range | JDK/Node/SDK mismatch | Select a compatible version; do not auto-upgrade |
| `TOOL_EXEC_FAILED` | Executable could not start | Permissions, corrupt install or bad path | Verify path and run a diagnostic |
| `PROCESS_EXIT_NONZERO` | External tool failed | Expo/Gradle/ADB error | Inspect captured output and underlying cause |
| `PROCESS_TIMEOUT` | Operation exceeded allowed duration | Hung process/network dependency | Inspect logs; retry only when safe |
| `PROCESS_CANCELLED` | User cancelled operation | Cancellation requested | Confirm child process cleanup |
| `PROCESS_CLEANUP_FAILED` | Owned child process remains | OS process-tree termination failure | Show process identifiers and recovery guidance |
| `BUILD_VALIDATION_FAILED` | Build preflight failed | Missing config/toolchain/signing | Resolve listed blockers |
| `BUILD_ARTIFACT_MISSING` | Expected output absent | Build failed or output path differs | Inspect Gradle output and selected variant |
| `ARTIFACT_INVALID` | Artifact metadata invalid | Truncated/wrong output | Rebuild and validate artifact |
| `SIGNING_PROFILE_INVALID` | Signing configuration incomplete | Missing alias or credential reference | Review profile without exposing secret |
| `SIGNING_VERIFICATION_FAILED` | Signature does not match expectation | Wrong key or unsigned artifact | Verify certificate fingerprint and profile |
| `CREDENTIAL_STORE_UNAVAILABLE` | OS secret store unavailable | Windows credential facility error | Repair OS account/store; do not fall back to plaintext |
| `ADB_UNAVAILABLE` | ADB cannot be started | SDK path or platform-tools missing | Configure platform-tools |
| `DEVICE_UNAUTHORIZED` | Device has not authorized this host | RSA authorization pending | Unlock device and approve host |
| `DEVICE_OFFLINE` | Device not ready | Cable/network/ADB state | Reconnect and refresh devices |
| `DATABASE_ERROR` | Local persistence failed | Locked/corrupt/unwritable DB | Preserve DB; follow recovery instructions |
| `MIGRATION_FAILED` | Schema migration failed | Incompatible/corrupt schema | Restore verified backup and report diagnostics |
| `PERMISSION_DENIED` | Operation not permitted | Filesystem or OS permission | Review target path and access |
| `NETWORK_UNAVAILABLE` | Dependency/download service unreachable | Offline/proxy/DNS | Check connection; local-only features remain available |
| `INTERNAL_ERROR` | Unexpected application failure | Unhandled defect | Capture redacted diagnostic bundle |

## Error payload
The API contract defines the canonical payload. Minimum fields: `code`, `message`, `retryable`, `correlationId`; optional `details`, `remediation`, `jobId`. Details must be typed and safe to display.

## Rules
- Never use message text as a programmatic error identifier.
- Preserve raw tool output locally, with redaction.
- Retry only when the operation is known to be safe and idempotent.
- Do not convert unknown failures into success or a misleading generic build status.
- Add tests for every new stable error code.
