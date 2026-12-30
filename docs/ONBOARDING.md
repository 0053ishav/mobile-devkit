# Onboarding Specification

## Goals
Move a developer from first launch to a validated project without unexpectedly changing their system or project.

## First-run journey
1. Welcome: explain local-first operation and data boundaries.
2. Storage: show application data location and retention controls.
3. Environment scan: detect Node, package manager, Java, Android SDK, ADB and Git.
4. Results: group ready, missing, incompatible and unverified tools.
5. Project: add folder or skip.
6. Detection: show framework, package manager, Expo SDK and native directory evidence.
7. Preflight: run read-only checks and explain next steps.

## Guidance
Link to official downloads; show paths/versions and why each tool is needed. Never silently install tools, run package scripts, execute Prebuild or edit environment variables.

## Returning users
Skip the full wizard; surface relevant changes such as missing tools or moved projects.

## Acceptance
A new user completes onboarding using keyboard only, understands read-only steps and registers a project without modifying its files.