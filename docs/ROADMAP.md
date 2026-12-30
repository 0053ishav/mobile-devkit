# Product roadmap

This roadmap includes the complete product vision. Phases are sequencing guidance, not a reduction of long-term scope.

## Phase 0 — Product and engineering foundation
- Finalize requirements and architecture.
- Establish repository conventions and CI.
- Create Tauri/React/Rust shell.
- Establish typed command/event contracts.
- SQLite migrations and app data directory.
- Security baseline and threat model.
- Windows packaging proof of concept.

## Phase 1 — Project workspace and toolchain intelligence
- Multi-project registration.
- Read-only Expo project detection.
- Package manager and SDK detection.
- Node/JDK/Android SDK/ADB/Git checks.
- Compatibility diagnostics.
- Project overview and settings.
- Persistent local preferences.

## Phase 2 — Complete local build centre
- Existing native Gradle builds.
- Expo Prebuild-assisted workflow with confirmation and diff.
- Debug APK, release APK and AAB.
- Build profiles and environment selection.
- Signing manager and OS credential integration.
- Live build output and cancellation.
- Artifact validation, metadata and checksums.
- Build history and log retention.

## Phase 3 — Device manager
- ADB discovery.
- USB and wireless debugging.
- Emulator discovery and launch.
- Install/uninstall/launch/force-stop.
- Screenshot capture.
- Device details and troubleshooting.

## Phase 4 — Inspector and diagnostics
- Logcat streaming and filters.
- Crash grouping and stack trace display.
- Metro integration.
- React Native DevTools launch/integration.
- Supported network inspection.
- Diagnostic bundle export and redaction.

## Phase 5 — Release management
- Version name/code management.
- Git status and branch validation.
- Changelog drafting.
- Release notes.
- Signing and artifact validation.
- Release archive and history.
- Publishing integration research and implementation.

## Phase 6 — Environment and workflow automation
- Environment profile management.
- Safe `.env` editing and diff.
- Saved build workflows.
- Build-then-install and validation flows.
- User-approved scripts.
- Workflow templates.

## Phase 7 — Advanced developer experience
- Performance and memory integrations.
- Advanced artifact inspection.
- Build comparison and analytics.
- Better failure classification.
- Project configuration health checks.
- Keyboard shortcut customization.
- Accessibility and localization.

## Phase 8 — AI assistance
- Opt-in log analysis.
- Build failure explanations.
- Draft remediation patches.
- Configuration reviews.
- Release note generation.
- Consent, redaction and human approval controls.

## Phase 9 — Community and ecosystem
- Public documentation and contribution process.
- Issue templates and support bundles.
- Extension/plugin API after security review.
- Community workflow templates.
- Integration ecosystem.

## Phase 10 — Pro and team capabilities
- Optional accounts and team workspaces.
- Shared non-secret configuration.
- Shared build metadata.
- Team release coordination.
- Advanced automation and analytics.
- Optional remote build orchestration.

## Phase 11 — Platform expansion
- macOS support.
- Linux support.
- Broader React Native workflows.
- Additional frameworks only after validated demand.

## Release gates

A phase is not complete merely because UI exists. Each feature needs tests, error handling, documentation, security review and acceptance criteria. Build and signing features require real-device and real-artifact validation.