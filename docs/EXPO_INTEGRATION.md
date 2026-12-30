# Expo Integration Specification

## Scope
Integrate official Expo CLI workflows for project inspection and explicit native project preparation. Local Android compilation is performed through the project's Gradle Wrapper, not a Windows EAS cloud-build dependency.

## Responsibilities
Detect Expo SDK/configuration, inspect build profiles and environment needs, provide preflight checks, prepare native projects only with consent, and hand normalized Android build requests to the Gradle adapter.

## CLI execution
Resolve the project package manager and local Expo CLI where available. Prefer project-local tooling and lockfile-consistent package execution. Do not silently install or update Expo CLI or project dependencies.

## Prebuild
If native Android files are absent, explain that Prebuild generates/updates native project files using app config and config plugins. Show a plan and expected file changes; require explicit approval. Never run `prebuild --clean` silently. Offer backup/diff review and preserve user edits.

## Existing native project
When `android/` exists, offer building it as-is. Do not regenerate native files unless the user explicitly chooses that action.

## Environment and profiles
Read Expo app config and build profile metadata without leaking secret values. Explain that `EXPO_PUBLIC_*` values are embedded in client bundles and are not secrets.

## Compatibility
Use the compatibility matrix to validate SDK, Node and native toolchain combinations. Unknown combinations produce warnings, not fabricated support claims.

## Failures
Map CLI absence, invalid config, plugin failure, prebuild mutation conflict and unsupported SDK into stable error codes with preserved diagnostics.

## Tests and acceptance
Test managed/CNG, prebuilt, bare-with-Expo-modules, config plugins, profiles, environment variables, offline dependency failure and user cancellation. Confirm no mutation before approval and no clean prebuild without explicit consent.
