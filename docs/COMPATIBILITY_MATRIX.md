# Compatibility Matrix

**Status: Draft — validate against automated Windows CI before declaring support.**

This document defines the compatibility policy. Exact minimum versions are intentionally not claimed until tested against representative Expo projects.

## Platform
| Component | Initial target | Policy |
|---|---|---|
| Desktop OS | Windows 10/11 x64 | Establish a tested minimum Windows build before beta |
| CPU | x64 | ARM64 is not promised for initial release |
| Desktop shell | Tauri 2 | Pin a supported minor range |
| UI runtime | Bundled WebView2 | Detect and explain missing/outdated runtime |

## Development toolchain
| Component | Supported policy |
|---|---|
| Node.js | Active LTS lines validated against selected Expo SDK |
| Package managers | npm, pnpm and Yarn when lockfile/project metadata identifies them |
| Expo | SDK versions listed in the release-specific matrix below |
| React Native | Versions supported by each Expo SDK and tested bare projects |
| JDK | JDK versions supported by the project's Android Gradle Plugin |
| Gradle | Prefer the project's Gradle Wrapper; never silently replace it |
| Android Gradle Plugin | Version must match the wrapper and JDK compatibility constraints |
| Android SDK | Required platform/build-tools versions detected per project |
| ADB/platform-tools | Supported current platform-tools release; user-configurable path |
| Git | Supported CLI version detected at runtime |

## Expo SDK release matrix
No Expo SDK release is certified by this draft. Before beta, add rows containing SDK, React Native version, Node range, JDK, AGP, Gradle, Android compile/target SDK and test status. Derive values from official Expo and Android documentation and validate with CI fixtures.

## Runtime behaviour
- Distinguish supported, tested, detected-but-untested and unsupported combinations.
- Warn rather than block when safe to proceed and the incompatibility is not definitive.
- Block only when the toolchain cannot execute the requested operation safely.
- Display detected versions and the source of each detection.
- Never auto-upgrade system tools or a project's wrapper.

## Validation
Maintain fixture projects for each supported Expo SDK and representative bare React Native projects. Run environment detection and build smoke tests on clean Windows runners. Update this matrix with every release.
