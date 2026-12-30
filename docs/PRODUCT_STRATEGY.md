# Product strategy

## 1. Vision

Make Mobile DevKit the local development command centre for Expo and React Native developers on Windows: build, inspect, debug, test and release mobile applications from one dependable desktop workspace.

## 2. Problem

Expo developers routinely move between terminals, Android Studio, SDK Manager, ADB, log viewers, Git tools, environment files and cloud build dashboards. Toolchain setup and native Android build failures are particularly difficult for developers who primarily work in JavaScript/TypeScript.

Mobile DevKit reduces context switching and makes native workflows understandable without hiding the underlying tools.

## 3. Target users

### Primary
- Independent Expo and React Native developers on Windows.
- Developers who prefer local builds or have limited cloud build credits.
- Small teams maintaining multiple Expo applications.

### Secondary
- Mobile development agencies.
- React Native learners who need guided toolchain setup.
- Developers who need repeatable local release workflows.

### Not the initial target
- Native Android-only teams that do not use Expo/React Native.
- Large enterprise device fleets requiring centralized MDM.
- Hosted CI providers competing on remote build infrastructure.

## 4. Positioning

**Mobile DevKit is the local-first Expo developer workstation.**

It is not a replacement for Expo, Android Studio, Gradle, ADB or React Native DevTools. It coordinates these tools through a coherent UX and adds project-aware validation, workflow automation, history and diagnostics.

## 5. Differentiators

1. Windows-first native local builds without requiring EAS cloud build.
2. Project-aware Expo and Android toolchain diagnostics.
3. Safe, guided signing and credential handling.
4. Unified build, device, logs and release workflows.
5. Local-first privacy with no mandatory account.
6. Clear explanations and actionable diagnostics instead of opaque command output.

## 6. Product principles

- Local-first: project source and credentials remain local by default.
- Explicit mutation: no automatic prebuild, dependency installation, version bump or file rewrite without user intent.
- Transparent execution: show commands, progress, output and artifacts.
- Safe defaults: protect signing keys and production configuration.
- Toolchain honesty: surface the exact tool and version used.
- Interoperability: work with normal Expo projects and existing native folders.
- Incremental complexity: basic tasks are simple; advanced controls remain available.

## 7. Product pillars

1. Project workspace — discover, inspect and organize projects.
2. Build and signing — local APK/AAB generation, profiles and artifact validation.
3. Devices — ADB, emulators, installation and app controls.
4. Inspector — logs, crashes, React Native DevTools integration and supported network diagnostics.
5. Release operations — versions, changelogs, validation, artifacts and publishing integrations.
6. Developer environment — SDK/toolchain management, environment profiles and diagnostics.
7. Automation and intelligence — repeatable workflows, build diagnosis and optional AI assistance.
8. Team and cloud extensions — optional sync, shared workflows and remote capabilities in later editions.

## 8. Business model

Use an open-core approach, subject to a final license and contribution policy.

### Community
Local project management, toolchain diagnostics, local builds, signing, device operations, logs, build history and core release workflows.

### Pro (future)
Advanced diagnostics, AI-assisted troubleshooting, workflow automation, richer analytics and productivity features. Do not paywall basic local APK/AAB builds.

### Team/Cloud (future)
Optional shared configuration, team build history, release coordination and remote orchestration. Cloud must remain optional and must never be required for local functionality.

## 9. Success measures

- Time from opening a supported Expo project to a successful debug APK.
- Percentage of first-run environment checks that produce actionable remediation.
- Successful local signed AAB builds across supported Expo SDK/toolchain combinations.
- Build failure diagnosis usefulness.
- Device detection and install success rate.
- Repeat usage across multiple projects.
- Crash-free desktop sessions and safe cancellation rate.
- Community adoption, issue resolution time and contributor retention.

## 10. Competitive posture

Integrate with official tools and established debugging surfaces. Do not attempt to clone Android Studio or implement a second React Native debugger. The product value is orchestration, guidance, safety and a cohesive workflow.