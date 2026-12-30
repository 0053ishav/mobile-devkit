# User Flows

**Status: Draft.** Flows describe expected journeys, not final pixel-level UI.

## Add a project
Open Projects → Add project → select folder → read-only scan → review detected framework/package manager/native state → register. No project files change.

## Diagnose toolchain
Open Environment → run checks → inspect detected versions and warnings → open remediation guidance → user fixes tools → rerun checks.

## Build APK/AAB
Select project → choose profile/artifact/variant → preflight → review plan and warnings → approve any required Prebuild → build → view streamed progress/logs → validate artifact/signature → save history and open artifact location.

## Connect device
Open Devices → refresh → choose device → resolve unauthorized/offline state → select artifact → confirm install → view result → optionally launch app or open Logcat.

## Manage signing
Open Signing → create/import keystore → review warnings → store secrets in OS credential store → create profile → verify certificate metadata → select profile during release build.

## Prepare release
Select project → inspect Git/version/signing/artifact state → review proposed version/changelog → resolve blockers → confirm any file changes → produce release checklist/artifacts.

## Recover interrupted work
On restart, show active/unfinished jobs from durable state → query process status and cleanup → reconcile job state → offer logs and safe next action. Never claim a process is running solely from stale UI state.

## Accessibility and safety
Every flow must be keyboard-operable, provide clear focus and status announcements, and distinguish preview from execution. Destructive actions require explicit confirmation.
