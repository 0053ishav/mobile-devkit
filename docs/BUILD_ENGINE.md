# Build engine specification

## 1. Purpose

Provide reliable local Android builds for Expo and React Native projects on Windows without requiring EAS cloud builds.

## 2. Supported build paths

### Existing native Android project
Use the project's Gradle Wrapper (`gradlew.bat`) from the Android project directory. Discover tasks and variants from project configuration where practical.

Common tasks:
- `assembleDebug` — debug APK.
- `assembleRelease` — release APK.
- `bundleRelease` — release AAB.

Do not assume every project uses the default module name or build variants.

### Expo project without native Android directory
Offer Expo Prebuild as an explicit preparation step. Explain that it generates native project files and may update generated configuration. Show Git status and recommend a clean working tree or backup. Require confirmation.

After native generation, invoke Gradle Wrapper.

### EAS configuration
Read `eas.json` for profile intent and environment clues, but do not imply that EAS cloud or Windows EAS local build is being used. Translate supported settings into local build configuration only when semantics are equivalent. Clearly identify unsupported EAS-only settings.

## 3. Preflight checks

- Project directory exists and is readable.
- `package.json` and Expo configuration can be parsed.
- Package manager and lockfile identified.
- Node executable found and version recorded.
- Java executable found and version recorded.
- Android SDK path found.
- Required SDK platforms/build tools available.
- Gradle Wrapper present or native generation offered.
- Disk space adequate.
- Project is not already running a conflicting build.
- Signing requirements satisfied for release.
- Environment selection resolved.

## 4. Build profiles

Default profiles:

| Profile | Output | Signing |
|---|---|---|
| Development | Debug APK | Debug keystore |
| Preview | Release APK | Configured preview/upload key |
| Production APK | Release APK | Production upload key |
| Production AAB | Release AAB | Production upload key |

Profiles are templates, not universal guarantees. Actual Gradle variants and signing configuration are project-specific.

## 5. Signing

- Import existing JKS/keystore.
- Generate a new keystore only when appropriate.
- Store passwords using Windows-protected credential storage.
- Store only credential references and non-secret metadata in SQLite.
- Resolve secrets at process launch and inject only required variables.
- Never print passwords or full environment maps.
- Never commit keystore files or credentials.
- Verify release artifact signature after build.
- Preserve existing Play upload key continuity.

A new keystore must not be generated as a replacement for an existing Play upload key without a deliberate, documented key-rotation process.

## 6. Build phases

1. Resolve project and profile.
2. Preflight toolchain.
3. Confirm project mutations, if any.
4. Resolve environment.
5. Resolve signing credentials.
6. Execute Expo preparation if explicitly requested.
7. Execute Gradle task.
8. Stream output and state changes.
9. Locate artifact.
10. Validate artifact and signature.
11. Compute checksum and collect metadata.
12. Persist build and artifact records.

## 7. Artifact validation

For APK:
- File exists and is non-empty.
- Package ID and version metadata can be read.
- Signature is present for release output.
- Signature certificate matches selected signing profile where verifiable.

For AAB:
- File exists and is non-empty.
- Bundle metadata can be inspected with available Android tooling.
- Signature is present and verified.
- Package ID and version metadata match expected project configuration.

Use official Android tooling such as `apksigner` and `bundletool` when installed/available. Report when a validation tool is missing; do not claim validation occurred.

## 8. Cancellation and recovery

- Cancellation is cooperative first, then process-tree termination.
- Do not kill unrelated Java/Gradle processes.
- Persist final cancelled state and logs.
- A cancelled build must not be marked successful even if a partial artifact exists.
- Clean build is an explicit option with a warning about time and cache impact.

## 9. Diagnostic classification

Classify common failure categories:
- Node/package manager missing or incompatible.
- Java missing or unsupported version.
- Android SDK missing.
- SDK platform/build tools missing.
- License not accepted.
- Gradle dependency resolution failure.
- Gradle plugin incompatibility.
- Expo config/plugin/prebuild failure.
- Kotlin/Java compilation failure.
- Resource/manifest merge failure.
- Signing configuration failure.
- Insufficient disk space.
- Artifact missing or invalid.

Provide evidence from logs and environment checks. Never fabricate a root cause.

## 10. Compatibility policy

Maintain a tested matrix of:
- Windows versions.
- Expo SDK versions.
- React Native versions.
- Node versions.
- JDK versions.
- Android Gradle Plugin and Gradle versions.
- Android SDK platform/build tools.

Do not hardcode one Java version as universally correct. Derive requirements from the project's Gradle/AGP configuration and tested Expo compatibility.