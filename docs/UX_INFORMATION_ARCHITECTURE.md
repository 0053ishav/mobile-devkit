# UX and information architecture

## 1. Navigation

Primary navigation:
- Overview
- Projects
- Builds
- Devices
- Inspector
- Releases

Secondary/settings:
- Toolchains
- Environments
- Signing
- Automation
- Preferences
- Help and diagnostics

Keep the active project visible globally. Project-specific pages should clearly show which project is in context.

## 2. Overview

Show:
- Active/recent projects.
- Toolchain health.
- Connected devices.
- Active build jobs.
- Recent artifacts.
- Recent failures and actionable warnings.

Avoid vanity metrics until they are useful.

## 3. Projects

Project list includes name, path, detected Expo SDK, package manager, native Android status, Git branch and last activity.

Project detail tabs:
- Summary
- Configuration
- Builds
- Devices
- Environment
- Releases
- Diagnostics

## 4. Build Centre

Primary workflow:
1. Project selector.
2. Build profile selector.
3. Artifact selector (APK/AAB).
4. Environment selector.
5. Preflight checklist.
6. Build plan and mutation warning.
7. Build execution with phase progress and live logs.
8. Artifact validation summary.
9. Actions: reveal file, copy path, install APK, inspect artifact.

Show concise failure summary first, with expandable raw logs and diagnostic evidence.

## 5. Devices

Show device connection state, model, Android version and authorization. Device actions must be explicit. Destructive operations such as clear data and uninstall require confirmation.

## 6. Inspector

Use tabs or panels for Logcat, crashes and supported React Native DevTools integrations. Preserve filters per project/device where practical. Provide pause/resume, copy and export.

## 7. UX principles

- No dead buttons or fake progress.
- Show real process state.
- Make long-running work cancellable when safe.
- Explain what a command will do before executing it.
- Display project mutations and affected paths.
- Use progressive disclosure for advanced Gradle options.
- Keep raw logs accessible.
- Make errors actionable and evidence-based.
- Keyboard shortcuts for frequent workflows.
- Accessibility: focus states, labels, contrast and screen-reader semantics.