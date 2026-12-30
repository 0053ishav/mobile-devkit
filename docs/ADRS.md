# Architecture decision records

## ADR-001: Windows-first desktop application
**Status:** Accepted

Build for Windows first because the initial audience and product validation are centered on Windows Expo developers. Keep platform-specific services behind interfaces to allow macOS/Linux later.

## ADR-002: Tauri 2 with React and TypeScript
**Status:** Proposed

Tauri provides a lightweight native desktop shell and Rust integration. React/TypeScript supports a productive UI ecosystem. Re-evaluate only if required integrations prove infeasible.

## ADR-003: Rust owns process and OS operations
**Status:** Accepted

Process lifecycle, filesystem operations, credential access and device integration belong in the native core. UI must not execute arbitrary shell commands.

## ADR-004: Local-first with SQLite
**Status:** Accepted

Core project, build and device workflows work locally. SQLite stores metadata and history. Cloud services are optional future extensions.

## ADR-005: Use Expo CLI and Gradle rather than EAS cloud build
**Status:** Accepted

The product's core value includes local builds on Windows. Use Expo for project-aware preparation and Gradle Wrapper for native Android compilation. Do not depend on EAS cloud build credits.

## ADR-006: Explicit Expo Prebuild
**Status:** Accepted

Prebuild can create or change native files. It must be presented as a project mutation with review and confirmation, never silently run.

## ADR-007: OS-protected signing credentials
**Status:** Accepted

Passwords must not be stored in plaintext SQLite or logs. Use Windows-protected credential storage and persist references only.

## ADR-008: Integrate with React Native DevTools
**Status:** Proposed

Avoid building a competing JS debugger. Integrate official supported debugging surfaces and add value through orchestration and UX.

## ADR-009: Open-core business model
**Status:** Proposed

Keep essential local functionality free and open. Explore paid advanced productivity and optional team/cloud features after product-market validation.