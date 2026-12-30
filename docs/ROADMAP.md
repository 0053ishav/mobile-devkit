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
```yaml phms:roadmap
phms_version: "0.1"
phases:
  - id: foundation
    title: "Product and engineering foundation"
    status: planned
    outcomes: ["Finalize requirements and architecture", "Establish repository conventions and CI", "Create Tauri/React/Rust shell", "Establish typed command/event contracts", "Bootstrap SQLite and app data directory", "Establish security baseline and threat model", "Prove Windows packaging"]
  - id: workspace-intelligence
    title: "Project workspace and toolchain intelligence"
    status: planned
    outcomes: ["Register multiple projects", "Read-only Expo project detection", "Package manager and SDK detection", "Node/JDK/Android SDK/ADB/Git diagnostics", "Compatibility diagnostics", "Project overview, settings and persistent local preferences"]
  - id: local-build-centre
    title: "Complete local build centre"
    status: planned
    outcomes: ["Existing native Gradle builds", "Expo Prebuild-assisted workflow with confirmation and diff", "Debug APK, release APK and AAB", "Build profiles and environment selection", "Signing manager and OS credential integration", "Live output and cancellation", "Artifact validation, metadata, checksums, build history and log retention"]
  - id: device-manager
    title: "Device manager"
    status: planned
    outcomes: ["ADB discovery", "USB and wireless debugging", "Emulator discovery and launch", "Install/uninstall/launch/force-stop", "Screenshot capture", "Device details and troubleshooting"]
  - id: inspector-diagnostics
    title: "Inspector and diagnostics"
    status: planned
    outcomes: ["Logcat streaming and filters", "Crash grouping and stack trace display", "Metro integration", "React Native DevTools integration", "Supported network inspection", "Diagnostic bundle export and redaction"]
  - id: release-management
    title: "Release management"
    status: planned
    outcomes: ["Version name/code management", "Git status and branch validation", "Changelog drafting and release notes", "Signing and artifact validation", "Release archive and history", "Publishing integration research and implementation"]
  - id: workflow-automation
    title: "Environment and workflow automation"
    status: planned
    outcomes: ["Environment profile management", "Safe .env editing and diff", "Saved build workflows", "Build-then-install and validation flows", "User-approved scripts", "Workflow templates"]
  - id: advanced-developer-experience
    title: "Advanced developer experience"
    status: planned
    outcomes: ["Performance and memory integrations", "Advanced artifact inspection", "Build comparison and analytics", "Better failure classification", "Project configuration health checks", "Keyboard shortcut customization", "Accessibility and localization"]
  - id: ai-assistance
    title: "AI assistance"
    status: planned
    outcomes: ["Opt-in log analysis", "Build failure explanations", "Draft remediation patches", "Configuration reviews", "Release note generation", "Consent, redaction and human approval controls"]
  - id: community-ecosystem
    title: "Community and ecosystem"
    status: planned
    outcomes: ["Public documentation and contribution process", "Issue templates and support bundles", "Extension/plugin API after security review", "Community workflow templates", "Integration ecosystem"]
  - id: pro-team
    title: "Pro and team capabilities"
    status: planned
    outcomes: ["Optional accounts and team workspaces", "Shared non-secret configuration and build metadata", "Team release coordination", "Advanced automation and analytics", "Optional remote build orchestration"]
  - id: platform-expansion
    title: "Platform expansion"
    status: planned
    outcomes: ["macOS support", "Linux support", "Broader React Native workflows", "Additional frameworks only after validated demand"]
```