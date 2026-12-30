# Product requirements document (PRD)

## 1. Product summary

Mobile DevKit is a Windows desktop workstation for Expo and React Native developers. It coordinates local project workflows, Android builds, signing, devices, debugging and releases.

## 2. Goals

- Reduce setup friction for Expo Android development.
- Make local APK and AAB builds accessible and repeatable.
- Safeguard signing credentials and project files.
- Provide a unified view of projects, devices, builds and diagnostics.
- Grow into a complete developer productivity platform without making cloud services mandatory.

## 3. Non-goals

- Replacing Expo CLI, Gradle, Android SDK or ADB.
- Replacing Android Studio as a full IDE.
- Guaranteeing inspection of encrypted or certificate-pinned network traffic.
- Supporting every native mobile framework in the initial product.
- Running arbitrary commands supplied by untrusted project content.
- Automatically changing project configuration without consent.

## 4. Personas

### Expo solo developer
Needs a reliable local build, clear environment diagnostics and a way to install/test builds on a physical Android device.

### Agency developer
Works across several projects and needs project-specific profiles, signing references, build history and release checks.

### React Native learner
Needs guided explanations for missing SDKs, Java versions, Gradle failures and device connection issues.

## 5. Core workflows

### Add a project
1. Choose a local directory.
2. Detect package manager and Expo/React Native configuration.
3. Inspect app config, SDK versions, scripts and native directory presence.
4. Display detected information and warnings.
5. Register the project without modifying files.

### Diagnose environment
1. Run read-only checks for Node, package manager, Java, Android SDK, platform tools and Git.
2. Detect versions and PATH conflicts.
3. Explain missing or incompatible requirements.
4. Provide remediation steps.
5. Re-run checks after user changes.

### Build an APK/AAB
1. Select project and build profile.
2. Select artifact type and environment.
3. Validate project and toolchain.
4. If native files are absent, offer an explicit Expo Prebuild preparation flow.
5. Validate signing requirements.
6. Show a build plan and expected project mutations.
7. Execute through the selected adapter.
8. Stream logs and progress.
9. Validate artifact and signature.
10. Save history and provide artifact actions.

### Connect and inspect a device
1. Detect ADB and attached devices.
2. Show authorization and connection status.
3. Select a device.
4. Install an APK, launch app or open logs.
5. Filter logs by package, severity and text.

### Prepare a release
1. Inspect Git status and current version metadata.
2. Propose version changes and changelog.
3. Validate application ID, version code, signing and artifact.
4. Present a release checklist.
5. Require confirmation before modifying or publishing anything.

## 6. Functional requirements

### Project management
- Register, remove and re-scan local projects.
- Detect Expo managed/prebuild/bare characteristics without assuming a single structure.
- Detect package manager and lockfile.
- Detect app identifier, display name, version and Android configuration where available.
- Support multiple projects and project-specific settings.
- Warn about dirty Git state before workflows that may mutate files.

### Environment and toolchains
- Detect Node.js, npm/pnpm/yarn, Java, Android SDK, platform-tools, emulator tools and Git.
- Inspect Gradle wrapper and Android Gradle Plugin metadata.
- Show version compatibility warnings.
- Support user-configured tool paths.
- Distinguish missing tools from tools that exist but cannot execute.
- Never silently install or upgrade system tools.

### Build and signing
- Support debug APK, release APK and release AAB where project configuration supports them.
- Support Expo prebuild preparation and direct Gradle execution.
- Read build profiles and relevant Expo configuration.
- Support project-specific environment selection.
- Stream stdout/stderr and phase events.
- Cancel builds safely and terminate owned child processes.
- Preserve complete diagnostic logs.
- Validate output existence, size, package metadata and signature as applicable.
- Store artifact metadata and history.
- Support keystore generation/import and secure credential references.
- Never overwrite or rotate signing keys automatically.

### Device management
- Detect USB and authorized wireless ADB devices.
- Display device model, Android version, serial alias and state.
- Install/uninstall packages with confirmation.
- Launch and force-stop applications.
- Clear app data only after explicit confirmation.
- Capture screenshots.
- Open filtered Logcat sessions.

### Inspector
- Real-time Logcat with severity, package, process and text filters.
- Search, pause, resume and export logs.
- Crash and fatal exception highlighting.
- React Native DevTools launch/deep-link integration where supported.
- Network inspection through supported React Native tooling or explicit app instrumentation.
- Clearly communicate unsupported visibility, especially for encrypted/pinned traffic.
- Performance and memory integrations where supported by official tooling.

### Release management
- Read version metadata from Expo configuration and native project.
- Propose version name/code changes.
- Generate draft changelog from Git history.
- Inspect branch, uncommitted changes and tags.
- Validate release configuration and signing.
- Organize artifacts by project/profile/version.
- Provide optional publishing integrations in a later phase.

### Environments
- Manage named environment profiles.
- Support `.env` conventions and Expo public environment variables.
- Mask secret values in UI and logs.
- Preview changes before writing files.
- Preserve unknown variables and comments where practical.
- Warn that values embedded into client applications are not secrets.

### Automation
- Save repeatable build and release workflows.
- Support preflight checks and post-build actions.
- Allow user-defined scripts only through explicit opt-in and clear trust warnings.
- Provide task history and failure context.

### AI assistance (optional, later)
- Explain build logs and classify likely causes.
- Suggest fixes with evidence and confidence.
- Generate draft remediation patches for review.
- Never apply patches or execute commands without user approval.
- Do not transmit source or logs to a model provider without explicit opt-in and disclosure.

### Cloud/team (optional, later)
- Account and team features must not gate local core functionality.
- Sync only explicitly selected metadata.
- Never sync signing keys or secret values.
- Support team workflow templates and release coordination.

## 7. Non-functional requirements

- Windows 10/11 support, with a declared minimum build after compatibility testing.
- No mandatory cloud connectivity for local workflows.
- Responsive UI during long-running processes.
- Process output must not be lost on UI navigation.
- Robust cancellation and crash recovery.
- Accessible keyboard navigation and readable contrast.
- Structured logs with secret redaction.
- Database migrations and backups.
- Clear toolchain compatibility matrix.
- Signed installer and update packages for public distribution.

## 8. Acceptance criteria

- A supported Expo project can be registered without modifying its files.
- Environment checks identify missing Node/Java/Android SDK components.
- A project with native Android files can build a debug APK through Gradle Wrapper.
- A supported release configuration can produce a signed AAB.
- Signing secrets are not stored in plaintext SQLite or logs.
- Build cancellation terminates processes started by the build job without killing unrelated processes.
- Build history survives application restart.
- A connected authorized Android device can be detected and receive an APK.
- User is warned before Prebuild or other project mutations.
- All unsupported scenarios return actionable explanations rather than fabricated success.

## 9. Open product questions

- Exact minimum Windows version.
- Supported Expo SDK matrix and maintenance policy.
- Whether package/toolchain installers are bundled or guided downloads.
- Final open-source license and contribution governance.
- Pro feature boundary and pricing after user validation.