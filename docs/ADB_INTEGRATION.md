# ADB Integration Specification

## Scope
Discover Android devices and provide controlled install, launch, package and Logcat operations through platform-tools.

## Discovery
Resolve configured or detected `adb.exe`; query server/device state; normalize USB and wireless devices. Treat serials as sensitive identifiers in exported diagnostics and allow display aliases.

## Device states
Represent device states such as device, unauthorized, offline and recovery/sideload where reported. Show model and Android version only when available. Refresh without blocking the UI.

## Operations
- List and refresh devices.
- Install a selected APK with clear target and confirmation.
- Launch or force-stop a package.
- Uninstall only after confirmation.
- Clear app data only after a stronger explicit confirmation.
- Start/stop filtered Logcat sessions.
- Capture screenshots where supported.

## Logcat
Use structured filters for severity, package/process and text. Support pause/resume, bounded live buffers and export of selected logs. Preserve raw diagnostic output locally subject to retention controls.

## Safety
Never silently uninstall or clear data. Confirm device identity before destructive actions. Do not run arbitrary ADB shell commands from the UI. Wireless debugging requires explicit user configuration.

## Errors and tests
Map missing ADB, unauthorized/offline device, multiple matches, disconnect during install and non-zero command exit. Test physical devices and emulators across supported Android versions; mock ADB for deterministic unit tests.
