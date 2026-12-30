# Mobile DevKit

**Build locally. Debug deeply. Ship confidently.**

Mobile DevKit is a Windows-first, local-first developer workstation for Expo and React Native developers. It brings project discovery, environment diagnostics, native Android builds, signing, device management, debugging and release workflows into one desktop application.

> Product direction: open-source core, optional paid Pro and cloud capabilities later. Core local workflows must not require an account or cloud service.

## Product goals

- Build debug and release APKs and signed AABs locally on Windows.
- Help Expo developers understand and validate their Android toolchain.
- Manage connected Android devices and emulators.
- Make logs, crashes and development diagnostics accessible.
- Support safe release preparation and artifact management.
- Keep source code, signing keys and secrets on the developer's machine by default.

## Planned stack

- Desktop shell: Tauri 2
- UI: React + TypeScript
- Native application core: Rust
- Local persistence: SQLite
- Build tooling: Expo CLI, Node.js, JDK, Android SDK and Gradle Wrapper
- Device integration: Android Debug Bridge (ADB)
- Version control integration: Git

## Documentation

Start with [docs/README.md](docs/README.md) for the documentation index. Product direction, complete feature catalogue, architecture, build engine, security, data model, UX, roadmap, testing and release strategy are documented there.

## Status

This repository contains the product and engineering specification. It is not yet an implemented desktop application. The roadmap covers the complete intended product, not only the first MVP.

## Principles

1. Local-first and offline-capable wherever the underlying toolchain permits.
2. Never upload project source or signing material by default.
3. Never silently mutate a user's project.
4. Use existing official tooling rather than reimplementing Gradle, ADB or React Native debugging.
5. Make operations observable, cancellable where safe, and recoverable.
6. Prefer explicit, typed operations over arbitrary shell execution.

## License

The intended license for the open-source core is Apache-2.0. Add the license file and confirm third-party dependency notices before the first public source release.