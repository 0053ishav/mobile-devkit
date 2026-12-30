# Installation and First-Run Setup

**Status: Draft.** Installer details and exact minimum versions are pending compatibility validation.

## Prerequisites
- Supported Windows x64 version.
- WebView2 runtime where not already present.
- Node.js version compatible with the selected Expo SDK.
- A package manager used by the project.
- JDK compatible with the project's Android Gradle Plugin.
- Android SDK platform/build-tools and platform-tools (ADB).
- Git is recommended for source status and release workflows.

Mobile DevKit should detect prerequisites and link to official vendor installation instructions. It must not silently install or modify system toolchains.

## Installation
1. Download the installer from the official project release page.
2. Verify publisher signature and release checksum where published.
3. Run the installer without elevation unless a documented installer operation requires it.
4. Launch Mobile DevKit and review first-run permissions and data locations.

## First launch
1. Select the preferred workspace/projects directory (optional).
2. Run read-only environment diagnostics.
3. Review detected Node, package manager, Java, Android SDK, ADB and Git paths.
4. Resolve warnings or configure custom executable paths.
5. Add an existing Expo/React Native project.
6. Review project detection results; registration must not modify project files.
7. Run a non-mutating preflight before the first build.

## Project setup
Use the project's package manager and lockfile. Do not regenerate lockfiles or install dependencies without user confirmation. For projects without an Android directory, explain the Expo Prebuild implications and require explicit approval before generation.

## Troubleshooting
Use the error code and diagnostic details shown by the app. Redact credentials and personal paths before sharing logs publicly. See [ERROR_CATALOG.md](ERROR_CATALOG.md).

## Uninstall and data
Uninstalling the application must not delete registered projects, build artifacts or user-managed signing files. Explain the application data directory and offer a separate, explicit data-removal action.
