# Testing strategy

## 1. Testing layers

### Unit
- Project config parsing.
- Project classification.
- Toolchain version parsing.
- Build state transitions.
- Argument construction.
- Secret redaction.
- Artifact metadata parsing.
- Database repositories and migrations.

### Integration
- Process supervisor with controlled test executables.
- Gradle adapter against fixture projects.
- Expo adapter against fixture projects.
- ADB adapter with mocked command output and selected real-device tests.
- Credential store integration on Windows.
- Artifact signature verification.

### End-to-end
- Add an Expo project.
- Run environment diagnostics.
- Build debug APK.
- Build signed release AAB.
- Connect device and install APK.
- Stream Logcat.
- Restart app and verify build history.
- Cancel a long-running build and verify child-process cleanup.

## 2. Test fixtures

Maintain small fixture projects:
- Expo project without native directory.
- Expo project with generated Android directory.
- Expo + custom config plugin.
- Bare React Native project with Expo modules.
- Project with multiple Gradle variants.
- Deliberately broken toolchain/configuration fixtures.

Do not rely only on the main internal app project.

## 3. Compatibility matrix

Track tested combinations of:
- Windows 10/11 builds.
- Node versions.
- Expo SDK and React Native versions.
- JDK versions.
- Gradle and Android Gradle Plugin versions.
- Android SDK platforms/build tools.
- ADB versions.

## 4. Security tests

- Secret redaction in stdout/stderr.
- Credential storage is not plaintext.
- Frontend cannot invoke arbitrary executables.
- Path traversal and malformed paths rejected.
- Untrusted project scripts require explicit execution.
- Cancellation does not terminate unrelated processes.
- Update signature verification.
- No sensitive files in diagnostic export by default.

## 5. Quality gates

- Formatting and lint checks.
- Type checking.
- Rust tests and clippy.
- Dependency and license review.
- Windows CI build.
- Installer smoke test.
- Manual release build on clean Windows environment.
- Signed APK/AAB validation before release.