# Delivery Milestones

**Status: Baseline delivery plan — planning targets, not committed dates.**  
This file defines implementation milestones and their exit gates. The [product roadmap](ROADMAP.md) describes the full long-term product; this document turns the near-term work into verifiable engineering increments.

## Delivery rules

- Deliver in dependency order; do not start downstream integration before its contracts and safety boundaries are agreed.
- Every milestone produces working, testable software—not documentation or UI mockups alone.
- Keep Windows as the first supported desktop platform and Expo/React Native as the first project ecosystem.
- Prefer local-first operation. Cloud, AI and telemetry are not prerequisites for core functionality.
- No milestone is complete while critical security issues, data-loss risks or unhandled process-cleanup failures remain.
- Track work as GitHub issues grouped under milestone labels/projects. Dates are assigned only after sizing and capacity are known.

## Milestone 0 — Repository and application foundation

**Goal:** Establish a reproducible development and packaging baseline.

### Deliverables
- Tauri 2 + React + TypeScript + Rust workspace scaffold.
- Windows development setup and documented toolchain.
- Formatting, linting, type checking, Rust tests and CI workflow.
- Application shell, navigation, theme tokens and error boundary.
- App data directory and SQLite connection/migration bootstrap.
- Logging framework with secret/path redaction.
- Windows installer/package proof of concept.

### Exit criteria
- A clean Windows machine can follow setup documentation and run the app.
- CI builds and tests the application on the supported Windows runner.
- App starts, opens/closes cleanly and persists a versioned local database.
- No secrets are committed or emitted in test logs.
- Installer can be installed and uninstalled without touching user project files.

## Milestone 1 — Engineering contracts and runtime foundation

**Goal:** Make frontend/backend collaboration predictable before feature modules grow.

### Deliverables
- Versioned command/request/response contracts and shared fixtures.
- Event envelope, event types, sequencing and reconnect/snapshot rules.
- Central process supervisor with Windows process-tree ownership.
- Structured error catalog mapped to UI remediation.
- Compatibility detection and initial tested toolchain matrix.
- Typed job state model, cancellation and durable job snapshots.
- Security review of path validation, process execution and secret handling.

### Exit criteria
- Frontend can invoke typed commands and consume typed events without ad-hoc payloads.
- Process supervisor handles stdout/stderr, Unicode, large output, timeout and cancellation.
- Cancellation terminates owned child processes and reports cleanup outcome.
- Event gaps/duplicates are recoverable through job snapshots.
- Errors are stable machine-readable codes; no secret values enter logs/events.
- Contract, process and error tests pass in CI.

## Milestone 2 — Project workspace and Expo intelligence

**Goal:** Register Expo/React Native projects and explain their readiness without changing them.

### Deliverables
- Multi-project registration and workspace switcher.
- Read-only project detection for Expo managed/CNG, prebuilt and bare RN.
- Monorepo/package-manager/lockfile detection.
- Node, package manager, Expo SDK, JDK, Android SDK, Gradle and ADB diagnostics.
- Project overview, settings and persisted local preferences.
- Compatibility warnings and actionable setup guidance.

### Exit criteria
- Supported fixture projects are classified with evidence and confidence.
- Registration and inspection do not modify project files or execute project scripts.
- Missing, incompatible and unknown tools are clearly distinguished.
- Project switching updates all project-scoped data; no hard-coded project assumptions.
- Permission errors, malformed config, Unicode paths and monorepos are tested.

## Milestone 3 — Local Android build centre

**Goal:** Build installable APKs and distributable AABs on the developer's Windows machine.

### Deliverables
- Build plan/preflight and explicit approval for project mutations.
- Existing-native-project Gradle Wrapper integration.
- Expo Prebuild-assisted flow with reviewable plan/diff and explicit confirmation.
- Debug APK, release APK and AAB build profiles.
- Build variant/flavor selection and environment profiles.
- Signing profile lifecycle and OS-backed credential storage.
- Live output, progress, cancellation and build history.
- Artifact discovery, validation, metadata and checksums.

### Exit criteria
- A supported sample Expo project produces a valid APK locally.
- A supported release configuration produces a valid AAB.
- Artifacts are validated; signing certificate/fingerprint is displayed without exposing key material.
- Signing secrets never appear in SQLite, logs, events or command-line arguments.
- No Prebuild or destructive clean runs without explicit user approval.
- Failed/cancelled builds leave no orphaned owned processes and preserve project data.
- Build results are reproducible from documented profiles on the supported matrix.

## Milestone 4 — Device manager

**Goal:** Connect local build output to Android devices and emulators.

### Deliverables
- ADB discovery and configurable platform-tools path.
- USB/wireless device states and authorization guidance.
- Emulator discovery and launch where supported.
- Install, launch, force-stop and uninstall actions.
- Device details and screenshot capture.

### Exit criteria
- Physical device and emulator are discovered with accurate state.
- APK installation and launch work on supported devices.
- Unauthorized/offline/disconnected states have actionable errors.
- Device operations are cancellable where the underlying tool supports it.
- Destructive actions clearly identify the target device/app and require confirmation where appropriate.

## Milestone 5 — Inspector and diagnostics

**Goal:** Reduce debugging time after a build is installed.

### Deliverables
- Logcat streaming, filters, search and export.
- Crash/stack-trace presentation and grouping.
- Metro process integration and lifecycle.
- React Native DevTools launch/integration.
- Redacted diagnostic bundle export.
- Bounded log storage and retention controls.

### Exit criteria
- High-volume logs remain responsive and bounded.
- Logs can be filtered, searched and exported without leaking configured secrets.
- Process sessions can be stopped and do not outlive the app unexpectedly.
- Diagnostic bundles are previewable and user-initiated.

## Milestone 6 — Release management

**Goal:** Make release preparation repeatable and verifiable.

### Deliverables
- Version name/code inspection and controlled editing.
- Git status/branch checks.
- Changelog and release-note drafting.
- Release archive/history and artifact/signature validation.
- Publishing integration research; implement only after provider/API and credential review.

### Exit criteria
- Release readiness report identifies version, branch, signing and artifact status.
- Changes to project version files are previewed and approved.
- Release notes do not invent commits or changes.
- Publishing actions require explicit confirmation and auditable results.

## Milestone 7 — Workflow automation and environment profiles

**Goal:** Reduce repeated manual steps without sacrificing control.

### Deliverables
- Environment profile management and safe .env editing with diff.
- Saved build workflows and templates.
- Build-then-install/validate sequences.
- User-approved scripts and execution boundaries.

### Exit criteria
- Workflow steps are typed, inspectable and cancellable.
- Secrets are masked and never included in exported workflow definitions.
- Scripts require explicit trust/approval and run without elevation by default.
- Partial failure reports completed and skipped steps accurately.

## Milestone 8 — Product hardening and public beta

**Goal:** Make the core local developer workflow reliable for external users.

### Deliverables
- Accessibility and keyboard-navigation audit.
- Installer/update security and release signing.
- Backup/recovery verification for app-managed data.
- Privacy disclosures and support process.
- Compatibility expansion based on test evidence.
- User documentation, issue templates and support diagnostics.

### Exit criteria
- Release checklist passes on clean Windows environments.
- Upgrade, rollback/recovery and migration paths are tested.
- No unresolved critical/high security or data-loss defects.
- Core flows are usable with keyboard and screen reader.
- Supported compatibility claims match CI evidence.

## Later milestones — post-beta product expansion

These are strategic tracks, not prerequisites for the first useful release:

- **Advanced developer experience:** performance/memory integrations, artifact inspection, build comparison, configuration health and localization.
- **AI assistance:** opt-in log analysis and remediation drafts with data preview, redaction and human approval.
- **Plugin ecosystem:** permissioned extension API after threat modelling and review.
- **Pro/team/cloud:** optional accounts, shared non-secret metadata and team release coordination.
- **Platform expansion:** macOS and Linux after demand and platform-specific validation.

## Cross-milestone definition of done

Every feature must include:
- Acceptance criteria linked to PRD/technical specs.
- Unit, integration and relevant Windows end-to-end tests.
- Structured errors, logs and recovery behaviour.
- Security/privacy review proportional to risk.
- Accessibility and UX states (loading, empty, error, success).
- Updated docs, compatibility notes and release notes where relevant.
- No silent project mutation, credential exposure or unowned background process.

## Dependency overview

`M0 → M1 → M2 → M3 → M4 → M5 → M6 → M7 → M8`

Some work can overlap after interfaces are stable: design-system/accessibility work can progress alongside M0–M2; release engineering can begin during M0; later AI/cloud/plugin work must remain behind their security and privacy gates.

```yaml phms:milestones
phms_version: "0.1"
milestones:
  - id: m0-foundation
    title: "Repository and application foundation"
    status: planned
    goal: "Establish a reproducible development and packaging baseline."
    deliverables: ["Tauri 2 + React + TypeScript + Rust scaffold", "Windows setup and documented toolchain", "Formatting, linting, type checking, Rust tests and CI", "Application shell, navigation, theme tokens and error boundary", "App data directory and SQLite bootstrap", "Redacted logging framework", "Windows installer/package proof of concept"]
    exit_criteria:
      - id: "m0-foundation-c01"
        description: "Clean Windows setup can run the app"
        status: pending
      - id: "m0-foundation-c02"
        description: "CI builds and tests on supported Windows runner"
        status: pending
      - id: "m0-foundation-c03"
        description: "App starts/closes cleanly and persists a versioned database"
        status: pending
      - id: "m0-foundation-c04"
        description: "No secrets in source or test logs"
        status: pending
      - id: "m0-foundation-c05"
        description: "Installer install/uninstall does not touch user project files"
        status: pending
  - id: m1-runtime-contracts
    title: "Engineering contracts and runtime foundation"
    status: planned
    goal: "Make frontend/backend collaboration predictable before feature modules grow."
    deliverables: ["Versioned command/request/response contracts and fixtures", "Event envelope, sequencing and reconnect/snapshot rules", "Windows process-tree supervisor", "Structured error catalog", "Compatibility detection and tested toolchain matrix", "Typed job state, cancellation and durable snapshots", "Security review of paths, process execution and secrets"]
    exit_criteria:
      - id: "m1-runtime-contracts-c01"
        description: "Typed commands and events work without ad-hoc payloads"
        status: pending
      - id: "m1-runtime-contracts-c02"
        description: "Supervisor handles stdout/stderr, Unicode, large output, timeout and cancellation"
        status: pending
      - id: "m1-runtime-contracts-c03"
        description: "Cancellation terminates owned children and reports cleanup"
        status: pending
      - id: "m1-runtime-contracts-c04"
        description: "Event gaps/duplicates recover through snapshots"
        status: pending
      - id: "m1-runtime-contracts-c05"
        description: "Stable machine-readable errors; no secrets in logs/events"
        status: pending
      - id: "m1-runtime-contracts-c06"
        description: "Contract, process and error tests pass in CI"
        status: pending
  - id: m2-project-workspace
    title: "Project workspace and Expo intelligence"
    status: planned
    goal: "Register Expo/React Native projects and explain readiness without changing them."
    deliverables: ["Multi-project registration and workspace switcher", "Read-only Expo managed/CNG, prebuilt and bare RN detection", "Monorepo/package-manager/lockfile detection", "Node, package manager, Expo SDK, JDK, Android SDK, Gradle and ADB diagnostics", "Project overview, settings and local preferences", "Compatibility warnings and setup guidance"]
    exit_criteria:
      - id: "m2-project-workspace-c01"
        description: "Fixture projects classified with evidence and confidence"
        status: pending
      - id: "m2-project-workspace-c02"
        description: "Inspection does not modify project files or execute project scripts"
        status: pending
      - id: "m2-project-workspace-c03"
        description: "Missing, incompatible and unknown tools distinguished"
        status: pending
      - id: "m2-project-workspace-c04"
        description: "Project switching updates all project-scoped data"
        status: pending
      - id: "m2-project-workspace-c05"
        description: "Permission errors, malformed config, Unicode paths and monorepos tested"
        status: pending
  - id: m3-android-build-centre
    title: "Local Android build centre"
    status: planned
    goal: "Build installable APKs and distributable AABs on Windows."
    deliverables: ["Build plan/preflight and approval for mutations", "Native Gradle Wrapper integration", "Expo Prebuild flow with reviewable diff and confirmation", "Debug APK, release APK and AAB profiles", "Build variant/flavor and environment profiles", "Signing lifecycle and OS-backed credentials", "Live output, progress, cancellation and history", "Artifact discovery, validation, metadata and checksums"]
    exit_criteria:
      - id: "m3-android-build-centre-c01"
        description: "Supported Expo sample produces valid APK"
        status: pending
      - id: "m3-android-build-centre-c02"
        description: "Supported release configuration produces valid AAB"
        status: pending
      - id: "m3-android-build-centre-c03"
        description: "Artifact and signing fingerprint validation without key exposure"
        status: pending
      - id: "m3-android-build-centre-c04"
        description: "Signing secrets absent from SQLite, logs, events and command-line arguments"
        status: pending
      - id: "m3-android-build-centre-c05"
        description: "No Prebuild/destructive clean without approval"
        status: pending
      - id: "m3-android-build-centre-c06"
        description: "Failed/cancelled builds leave no orphan processes and preserve project data"
        status: pending
      - id: "m3-android-build-centre-c07"
        description: "Builds reproducible from documented profiles"
        status: pending
  - id: m4-device-manager
    title: "Device manager"
    status: planned
    goal: "Connect local build output to Android devices and emulators."
    deliverables: ["ADB discovery and configurable platform-tools path", "USB/wireless states and authorization guidance", "Emulator discovery and launch", "Install, launch, force-stop and uninstall", "Device details and screenshot capture"]
    exit_criteria:
      - id: "m4-device-manager-c01"
        description: "Physical device and emulator discovered accurately"
        status: pending
      - id: "m4-device-manager-c02"
        description: "APK installation and launch work"
        status: pending
      - id: "m4-device-manager-c03"
        description: "Unauthorized/offline/disconnected states have actionable errors"
        status: pending
      - id: "m4-device-manager-c04"
        description: "Supported operations are cancellable"
        status: pending
      - id: "m4-device-manager-c05"
        description: "Destructive actions identify target and require confirmation where appropriate"
        status: pending
  - id: m5-inspector-diagnostics
    title: "Inspector and diagnostics"
    status: planned
    goal: "Reduce debugging time after a build is installed."
    deliverables: ["Logcat streaming, filters, search and export", "Crash/stack-trace presentation and grouping", "Metro integration and lifecycle", "React Native DevTools integration", "Redacted diagnostic bundle export", "Bounded log storage and retention"]
    exit_criteria:
      - id: "m5-inspector-diagnostics-c01"
        description: "High-volume logs remain responsive and bounded"
        status: pending
      - id: "m5-inspector-diagnostics-c02"
        description: "Log filtering/search/export does not leak configured secrets"
        status: pending
      - id: "m5-inspector-diagnostics-c03"
        description: "Process sessions stop and do not outlive app unexpectedly"
        status: pending
      - id: "m5-inspector-diagnostics-c04"
        description: "Diagnostic bundles are previewable and user-initiated"
        status: pending
  - id: m6-release-management
    title: "Release management"
    status: planned
    goal: "Make release preparation repeatable and verifiable."
    deliverables: ["Version name/code inspection and controlled editing", "Git status/branch checks", "Changelog and release-note drafting", "Release archive/history and artifact/signature validation", "Publishing integration research before implementation"]
    exit_criteria:
      - id: "m6-release-management-c01"
        description: "Readiness report identifies version, branch, signing and artifact status"
        status: pending
      - id: "m6-release-management-c02"
        description: "Version-file changes previewed and approved"
        status: pending
      - id: "m6-release-management-c03"
        description: "Release notes do not invent changes"
        status: pending
      - id: "m6-release-management-c04"
        description: "Publishing requires explicit confirmation and auditable results"
        status: pending
  - id: m7-workflow-automation
    title: "Workflow automation and environment profiles"
    status: planned
    goal: "Reduce repeated manual steps without sacrificing control."
    deliverables: ["Environment profiles and safe .env editing with diff", "Saved build workflows and templates", "Build-then-install/validate sequences", "User-approved scripts and execution boundaries"]
    exit_criteria:
      - id: "m7-workflow-automation-c01"
        description: "Workflow steps typed, inspectable and cancellable"
        status: pending
      - id: "m7-workflow-automation-c02"
        description: "Secrets masked and excluded from exported workflows"
        status: pending
      - id: "m7-workflow-automation-c03"
        description: "Scripts require approval and run without elevation by default"
        status: pending
      - id: "m7-workflow-automation-c04"
        description: "Partial failure reports completed and skipped steps accurately"
        status: pending
  - id: m8-public-beta
    title: "Product hardening and public beta"
    status: planned
    goal: "Make the core local developer workflow reliable for external users."
    deliverables: ["Accessibility and keyboard-navigation audit", "Installer/update security and release signing", "Backup/recovery verification", "Privacy disclosures and support process", "Evidence-based compatibility expansion", "User documentation, issue templates and support diagnostics"]
    exit_criteria:
      - id: "m8-public-beta-c01"
        description: "Release checklist passes on clean Windows environments"
        status: pending
      - id: "m8-public-beta-c02"
        description: "Upgrade, rollback/recovery and migration paths tested"
        status: pending
      - id: "m8-public-beta-c03"
        description: "No unresolved critical/high security or data-loss defects"
        status: pending
      - id: "m8-public-beta-c04"
        description: "Core flows usable with keyboard and screen reader"
        status: pending
      - id: "m8-public-beta-c05"
        description: "Compatibility claims match CI evidence"
        status: pending
```