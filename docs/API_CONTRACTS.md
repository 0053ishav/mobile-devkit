# Frontend–Rust API Contracts

**Status: Draft.** Normative direction for the Tauri command boundary; concrete Rust/TypeScript definitions must be kept in sync.

## Principles
- Commands are typed request/response operations, not arbitrary shell execution.
- Every command validates identifiers, paths, enum values and operation state in Rust.
- Use camelCase JSON fields at the UI boundary; Rust types may use idiomatic snake_case with explicit serialization.
- Return structured errors using the error catalog.
- Long-running operations return a job ID and publish events; do not hold a command open for the full build.

## Command envelope
Success returns a typed result. Failure returns `{ code, message, retryable, correlationId, details?, remediation? }`. Do not return secrets.

## Initial command surface
| Command | Request | Response |
|---|---|---|
| `project_list` | optional filters | project summaries |
| `project_register` | directory path | detected project + registered ID |
| `project_inspect` | project ID | read-only detection report |
| `project_remove` | project ID, removeLocalData=false | removal result |
| `environment_check` | optional project ID | toolchain report |
| `build_plan` | normalized build request | plan, warnings, mutations |
| `build_start` | approved plan ID | job ID + initial state |
| `build_cancel` | job ID | cancellation acknowledgement |
| `build_get` | job ID | durable job snapshot |
| `artifact_list` | project/filter | artifact metadata |
| `device_list` | optional refresh flag | device summaries |
| `device_install` | device ID + artifact ID | operation job/result |
| `logcat_start` | device ID + filters | session ID |
| `logcat_stop` | session ID | stopped status |

## Build request
Fields: `projectId`, `profileId`, `artifactKind` (`apk`|`aab`), optional `environmentId`, optional `variant`, and explicit preparation options. Destructive/clean operations require a separate reviewed plan and approval.

## Path handling
The UI sends paths as user-selected values. Rust canonicalizes and validates them, checks expected project boundaries and handles Windows path semantics. Never trust a frontend-only validation.

## Compatibility
Version the command contract when breaking changes are unavoidable. Prefer additive optional fields and explicit enum evolution. Unknown enum values must fail safely.

## Security
No command accepts a raw shell string. Credentials are referenced by opaque IDs and resolved only in the credential service. Do not return credential contents to the UI.

## Testing
Maintain shared contract fixtures consumed by TypeScript and Rust tests. Test malformed payloads, missing projects, stale IDs, permission failures and backward-compatible optional fields.
