# Project Detection Specification

## Purpose
Identify supported Expo and React Native projects without modifying them.

## Inputs
Canonical project directory, filesystem metadata and readable project manifests. Detection is read-only and must not install dependencies or execute project scripts.

## Detection signals
- `package.json` and dependency declarations.
- Lockfiles: npm, pnpm, Yarn.
- Expo config files and app configuration.
- React Native and Expo package versions.
- Presence of `android/` and `ios/`.
- Gradle wrapper and native Android settings.
- Workspace/monorepo indicators.

## Classification
Return one of: Expo managed/CNG (native directories absent), Expo prebuilt (native directories present), bare React Native with Expo modules, bare React Native, unknown/unsupported, or ambiguous. Classification includes confidence and evidence; do not infer certainty from a single filename.

## Output
Project summary, package manager, detected framework/version, app identity when available, native directory status, relevant paths, warnings and unresolved fields.

## Safety
Do not follow paths outside the selected project unexpectedly. Handle symlinks/reparse points, malformed JSON, inaccessible files and monorepos. Do not expose environment secrets.

## User experience
Show evidence and allow correction when detection is ambiguous. Registration must not change project files.

## Tests and acceptance
Fixture projects for each classification, monorepo layouts, malformed manifests, missing dependencies, symlinks, Windows paths, Unicode and permission failures. A scan must leave a before/after project-tree comparison unchanged.
