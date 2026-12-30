# Complete feature catalogue

This catalogue describes the intended product beyond the first release. Status is a planning classification, not a claim that functionality already exists.

## A. Home and workspace
- Multi-project dashboard.
- Recent projects and recent builds.
- Toolchain health overview.
- Connected device summary.
- Build queue and active process visibility.
- Warnings, update notices and activity timeline.
- Customizable workspace layout.

## B. Project intelligence
- Expo project detection.
- React Native and Expo SDK detection.
- Package manager and lockfile detection.
- App config inspection (`app.json`, `app.config.js`, `app.config.ts`).
- Native Android directory inspection.
- EAS configuration inspection without requiring EAS.
- Application ID, version, permissions and plugin summary.
- Dependency and configuration health checks.
- Git status and branch context.
- Project profiles and workspace grouping.
- Project templates and starter workflow presets (future).

## C. Toolchain manager
- Node.js detection and version checks.
- npm, pnpm, Yarn detection.
- JDK detection and compatibility checks.
- Android SDK and platform-tools detection.
- Emulator tooling detection.
- Gradle wrapper inspection.
- Android Gradle Plugin inspection.
- PATH conflict detection.
- Multiple toolchain profiles.
- Guided installation links and setup checklist.
- Optional managed tool downloads with checksum verification (future).
- Toolchain repair diagnostics.

## D. Build centre
- Debug APK builds.
- Release APK builds.
- Release AAB builds.
- Expo prebuild-assisted builds.
- Existing native project Gradle builds.
- Build profile editor.
- Build variant and flavor selection where supported.
- Environment selection.
- Build queue.
- Live output and structured phases.
- Build cancellation.
- Retry with same configuration.
- Build comparison and history.
- Artifact naming and organization.
- Build duration and size metrics.
- Gradle task selection for advanced users.
- Build cache controls with safe explanations.
- Dependency/cache diagnostics.
- Build log export.
- Build reproducibility metadata.
- Optional custom build hooks with explicit trust controls.

## E. Signing and credentials
- Generate upload keystore.
- Import JKS/keystore.
- Inspect alias and certificate metadata.
- Validate credentials.
- Associate credential reference with project/profile.
- Support separate debug, preview and production keys.
- Certificate expiry reminders.
- Backup/export guidance.
- Signing verification after build.
- Key rotation checklist and recovery documentation.
- Windows-protected credential storage.
- No cloud key storage in the default product.

## F. Artifact manager
- APK/AAB inventory.
- File size and checksum.
- Package ID and version metadata.
- Signature information.
- Artifact labels and notes.
- Open containing folder.
- Copy path.
- Install APK to selected device.
- Archive and retention settings.
- Compare artifacts.
- Bundletool-based AAB inspection where available.
- Export release bundle.

## G. Device manager
- ADB device discovery.
- USB device support.
- Wireless debugging/pairing support.
- Emulator discovery and launch.
- Device model and OS details.
- Install/uninstall.
- Launch/force-stop.
- Clear app data with confirmation.
- Screenshot capture.
- Device logs.
- App package inventory.
- Multiple-device selection.
- Device connection troubleshooting.
- Optional screen mirroring integration (future, subject to licensing and platform review).

## H. Inspector and debugging
- Logcat viewer.
- Severity and package filters.
- Search and saved filters.
- Pause/resume and export.
- Crash and fatal exception grouping.
- Stack trace formatting.
- React Native DevTools integration.
- Metro status and log integration.
- Network panel integration where supported.
- Request/response inspection with privacy controls.
- Performance and memory diagnostics.
- App process information.
- Debug session history.
- Diagnostics bundle export with secret redaction.

## I. Environment manager
- Named development/staging/production profiles.
- `.env` file discovery.
- Expo environment variable awareness.
- Variable validation and missing-key detection.
- Masked values.
- Safe diff/preview before file writes.
- Profile-specific build configuration.
- Warnings for values bundled into client applications.
- Optional encrypted local secret vault.

## J. Release manager
- Version name and version code management.
- Git branch and working-tree checks.
- Changelog draft from commits.
- Release notes editor.
- Git tag creation.
- Release checklist.
- Artifact signing and metadata validation.
- Release archive.
- Play Console publishing integration (future).
- Internal testing track workflow (future).
- Release history and rollback guidance.
- Update/version policy checks.

## K. Automation
- Saved workflows.
- Preflight checks.
- Build-then-install workflows.
- Build-then-validate workflows.
- Release preparation workflows.
- User-approved scripts.
- Workflow variables and conditions.
- Task logs and retry controls.
- Scheduled local maintenance tasks (future).

## L. AI assistance
- Build failure explanation.
- Log summarization.
- Error categorization.
- Toolchain remediation suggestions.
- Configuration review.
- Draft patch generation.
- Release note drafting.
- Context selection and redaction.
- Explicit consent before external processing.
- Human approval before applying changes or running commands.

## M. Team and cloud extensions
- Optional accounts.
- Team workspaces.
- Shared non-secret project settings.
- Shared build metadata.
- Team release coordination.
- Workflow template sharing.
- Remote build orchestration.
- Organization policy controls.
- Usage analytics with privacy controls.
- Cloud sync that excludes source and credentials by default.

## N. Platform expansion
- macOS support.
- Linux support.
- Additional React Native workflows.
- Native Android project support expansion.
- Additional mobile frameworks only after adapter architecture and demand validation.

## O. Product quality and operations
- In-app update system.
- Diagnostics and support bundle.
- Crash reporting with opt-in.
- Accessibility.
- Keyboard shortcuts.
- Localization.
- Documentation and onboarding.
- Plugin/extension API (future).
- Telemetry opt-in and transparent data policy.