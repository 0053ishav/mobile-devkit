# Documentation index

This folder is the source of truth for Mobile DevKit's product and engineering direction. Read the status labels in each document: draft/planned specifications are not claims of implemented behaviour.

## Product and experience
- [Product strategy](PRODUCT_STRATEGY.md) — vision, audience, positioning and business model.
- [Product requirements](PRD.md) — scope, capabilities and acceptance criteria.
- [Feature catalogue](FEATURE_CATALOG.md) — full feature inventory.
- [UX and information architecture](UX_INFORMATION_ARCHITECTURE.md) — navigation and interaction principles.
- [User flows](USER_FLOWS.md) — end-to-end journeys.
- [Screen specifications](SCREEN_SPECIFICATIONS.md) — screen responsibilities, actions and states.
- [Design system](DESIGN_SYSTEM.md) — tokens and shared components.
- [Keyboard shortcuts](KEYBOARD_SHORTCUTS.md) — proposed desktop bindings.
- [Accessibility](ACCESSIBILITY.md) — keyboard, screen-reader and visual requirements.
- [Onboarding](ONBOARDING.md) — first-run experience.
- [Roadmap](ROADMAP.md) — full product vision and long-term phases.
- [Delivery milestones](MILESTONES.md) — implementation sequence, deliverables and exit criteria.

## Engineering foundation and integrations
- [Technical architecture](TECHNICAL_ARCHITECTURE.md) — application boundaries and runtime.
- [API contracts](API_CONTRACTS.md) — frontend-to-Rust commands and payloads.
- [Event system](EVENT_SYSTEM.md) — build/process event semantics.
- [Error catalog](ERROR_CATALOG.md) — stable errors and remediation.
- [Compatibility matrix](COMPATIBILITY_MATRIX.md) — supported platform/toolchain policy.
- [Installation and setup](INSTALLATION_SETUP.md) — prerequisites and first run.
- [Process supervisor](PROCESS_SUPERVISOR.md) — process spawning, output, cancellation and cleanup.
- [Project detection](PROJECT_DETECTION.md) — read-only Expo/React Native detection.
- [Expo integration](EXPO_INTEGRATION.md) — Expo CLI and Prebuild.
- [Gradle integration](GRADLE_INTEGRATION.md) — tasks, variants and Android builds.
- [Signing specification](SIGNING_SPECIFICATION.md) — keystores and credential protection.
- [ADB integration](ADB_INTEGRATION.md) — devices and Logcat.
- [Database migrations](DATABASE_MIGRATIONS.md) — schema evolution and recovery.
- [Configuration specification](CONFIGURATION_SPECIFICATION.md) — settings and environment precedence.
- [Plugin architecture](PLUGIN_ARCHITECTURE.md) — future extension and permission boundaries.
- [Build engine](BUILD_ENGINE.md) — build orchestration and artifact handling.
- [Data model](DATA_MODEL.md) — local SQLite entities.
- [Security design](SECURITY.md) — product threat model and security controls.
- [Testing strategy](TESTING.md) — unit, integration and end-to-end coverage.
- [Architecture decisions](ADRS.md) — decisions and rationale.

## Operations and future capabilities
- [CI/CD](CI_CD.md) — automated checks and release pipelines.
- [Release checklist](RELEASE_CHECKLIST.md) — release readiness.
- [Update system](UPDATE_SYSTEM.md) — signed updates and recovery.
- [Privacy policy draft](PRIVACY_POLICY.md) — practices to finalize before launch.
- [Telemetry](TELEMETRY.md) — opt-in analytics and diagnostics.
- [Backup and recovery](BACKUP_RECOVERY.md) — local data and credential recovery.
- [AI assistant](AI_ASSISTANT_SPEC.md) — optional AI architecture and permissions.
- [Team and cloud](TEAM_CLOUD_SPEC.md) — future collaboration and sync.

## Repository governance
See root [CONTRIBUTING.md](../CONTRIBUTING.md), [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md), [SECURITY.md](../SECURITY.md) and [LICENSE](../LICENSE).

## Status and scope
This repository is specification-first, not an implemented desktop application. Exact compatibility versions remain unconfirmed until tested. Future capabilities are documented as planned and must pass their stated security/acceptance gates before implementation.
