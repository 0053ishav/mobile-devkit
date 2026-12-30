# Development guide

## 1. Repository layout

```text
mobile-devkit/
├── apps/
│   └── desktop/
│       ├── src/
│       │   ├── app/
│       │   ├── components/
│       │   ├── features/
│       │   └── services/
│       └── src-tauri/
│           └── src/
│               ├── commands/
│               ├── services/
│               ├── process/
│               ├── security/
│               └── database/
├── packages/
│   ├── shared-types/
│   ├── project-detector/
│   ├── build-engine/
│   ├── device-engine/
│   ├── log-engine/
│   └── artifact-manager/
├── docs/
└── README.md
```

## 2. Implementation conventions

- TypeScript strict mode.
- Rust modules organized by domain.
- UI feature modules must call typed service APIs, not shell commands.
- Centralized process supervisor.
- Database migrations are versioned and tested.
- Build adapters return normalized results.
- No secrets in frontend state longer than required.
- All filesystem mutations require explicit intent and error handling.
- Add tests alongside each adapter.

## 3. Suggested implementation order

1. Tauri shell and application navigation.
2. Typed command/event contract.
3. SQLite and project registration.
4. Project detector.
5. Toolchain detector.
6. Process supervisor.
7. Gradle build adapter.
8. Expo Prebuild workflow.
9. Signing and artifact validation.
10. ADB device adapter.
11. Logcat.
12. Release and environment workflows.

## 4. Local development prerequisites

The desktop app development environment requires the Tauri Windows prerequisites, Rust toolchain, Node.js and package manager. Android build execution additionally requires a compatible JDK and Android SDK. Exact versions should be documented in the compatibility matrix rather than permanently assumed here.

## 5. Contribution workflow

- Create an issue or explain the change.
- Keep pull requests focused.
- Include tests and documentation.
- Do not include personal project paths, credentials, keystores or `.env` files.
- Run formatting, lint, typecheck and tests before submitting.