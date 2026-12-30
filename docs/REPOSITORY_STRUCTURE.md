# Repository structure

The repository starts as a documentation-first scaffold. The following directories are planned and will be introduced as implementation begins:

```text
apps/desktop/                 Tauri desktop application
apps/desktop/src/             React + TypeScript UI
apps/desktop/src-tauri/       Rust native core
packages/shared-types/        Shared request/event contracts
packages/project-detector/    Expo project inspection
packages/build-engine/        Build orchestration and adapters
packages/device-engine/      ADB integration
packages/log-engine/         Logcat and diagnostics
packages/artifact-manager/   Artifact inspection and retention
docs/                         Product and engineering documentation
```

Do not create empty implementation packages solely to make the tree look complete. Add each package with its first tested responsibility.