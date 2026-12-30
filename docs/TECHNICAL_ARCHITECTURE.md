# Technical architecture

## 1. Architecture goals

- Windows-first desktop application.
- Local-first execution.
- Strict boundary between UI and operating-system operations.
- Adapter-based integrations with external tools.
- Build jobs observable, cancellable and recoverable.
- Secrets protected by OS facilities.
- Future platform expansion without rewriting product logic.

## 2. Proposed stack

| Layer | Technology | Responsibility |
|---|---|---|
| Desktop shell | Tauri 2 | Window, packaging, native bridge |
| UI | React + TypeScript | Screens, forms, visualizations |
| Native core | Rust | Commands, process lifecycle, filesystem and security |
| Persistence | SQLite | Projects, profiles, history and metadata |
| Build tools | Expo CLI + Gradle Wrapper | Project preparation and Android compilation |
| Runtime | Node.js + JDK | Expo CLI and Java build runtime |
| Android integration | Android SDK / ADB | Devices, install, logs and metadata |
| VCS | Git CLI or library | Branch, status, tags and changelog input |

## 3. Logical components

### Frontend
Feature modules: dashboard, projects, toolchains, builds, signing, artifacts, devices, inspector, environments, releases, automation and settings.

Frontend calls typed Tauri commands and subscribes to structured events. It must not construct arbitrary shell commands.

### Rust application core
- Command API: validates requests and authorization.
- Project service: project registration and inspection.
- Toolchain service: executable discovery and version checks.
- Process supervisor: starts, streams, cancels and reaps child processes.
- Build orchestrator: state machine and adapter selection.
- Credential service: OS-protected secret storage.
- Device service: ADB adapter.
- Artifact service: metadata and integrity checks.
- Database service: migrations and repositories.
- Event service: typed progress and log events.

### External adapters
- Expo adapter: project-aware Expo CLI operations and prebuild preparation.
- Gradle adapter: invokes project Gradle Wrapper on Windows.
- ADB adapter: device discovery, package operations and logcat.
- Git adapter: repository status, commits and tags.
- React Native DevTools adapter: launch and integration where supported.

## 4. Process execution

All external processes must be launched through a centralized process supervisor.

Requirements:
- Use executable path plus argument array; never concatenate untrusted shell strings.
- Set an explicit working directory.
- Inherit only required environment variables.
- Redact secret values from output.
- Stream stdout and stderr independently.
- Attach process/job identifiers to events.
- Track child processes and descendants where possible.
- Cancellation must terminate only processes owned by the job.
- Record exit code, duration and diagnostic output.
- Avoid blocking the UI thread.
- Apply timeouts only where operation semantics allow them.

Windows process-tree handling should use a Job Object or equivalent robust process-group strategy so cancelling Gradle does not leave orphaned Java processes.

## 5. Build state machine

`queued -> validating -> preparing -> building -> validating_artifact -> completed`

Failure and cancellation can occur from active states:
- `failed`
- `cancelled`

Every transition should be persisted. UI progress is derived from state and events, not guessed from log text alone.

## 6. Adapter contracts

Build adapters should accept a normalized build request and return a normalized job result. Adapter-specific options remain namespaced.

Example conceptual types:

```ts
type ArtifactKind = "apk" | "aab";
type BuildStatus =
  | "queued" | "validating" | "preparing"
  | "building" | "validating_artifact"
  | "completed" | "failed" | "cancelled";

interface BuildRequest {
  projectId: string;
  profileId: string;
  artifactKind: ArtifactKind;
  environmentId?: string;
  cleanBuild?: boolean;
}

interface BuildEvent {
  jobId: string;
  sequence: number;
  timestamp: string;
  kind: "state" | "stdout" | "stderr" | "progress" | "warning";
  message?: string;
  state?: BuildStatus;
}
```

## 7. Expo project handling

Support common Expo project forms:
- Managed/CNG project without committed native directory.
- Prebuilt project with `android/`.
- Bare React Native project with Expo modules.

Detection must be read-only. If `android/` is absent, show the proposed Prebuild operation and its effects. Never silently run `prebuild --clean`.

For generated native projects, provide a clear choice between:
- Generate/update native project using Expo Prebuild, with a reviewed diff and user confirmation.
- Build an existing native project without regeneration.

The product must explain that native configuration and config plugins can affect generated output.

## 8. Persistence and events

SQLite stores durable metadata and state. Large build logs and artifacts should live in files, with database references and retention settings. Events are transient UI notifications; durable job transitions are written to SQLite before publication.

Use database migrations from the beginning. Back up the local database before schema migrations that may alter user data.

## 9. Extensibility

Use interfaces/adapters for build, device, VCS, inspector and publishing providers. Do not introduce a public plugin API until permission boundaries, compatibility and signing are designed.

## 10. Failure handling

- Distinguish missing executable, non-zero exit, timeout, cancellation and invalid artifact.
- Preserve raw logs locally.
- Show concise summary plus expandable full output.
- Offer remediation based on detected facts, not generic guesses.
- Never automatically retry destructive or mutating operations.