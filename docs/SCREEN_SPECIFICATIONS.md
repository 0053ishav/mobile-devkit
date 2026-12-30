# Screen Specifications

**Status: Draft.** Component layouts are illustrative requirements; final designs may evolve.

| Screen | Primary content | Main actions | Important states |
|---|---|---|---|
| Dashboard | Recent projects, active jobs, toolchain health | Open project, run checks | Empty, loading, warning, active build |
| Projects | Registered project list and detection summary | Add, rescan, open, remove | Empty, scan error, ambiguous detection |
| Project detail | Framework, paths, profiles, recent activity | Build, inspect, configure | Missing path, unsupported project |
| Environment | Toolchain inventory and compatibility | Scan, configure paths | Missing, supported, unsupported, unknown |
| Build | Plan, profile, variant, artifact type, output | Preview, start, cancel | Validating, preparing, building, failed, cancelled |
| Build detail | Phase timeline, logs, artifact result | Copy diagnostics, open artifact | Reconnecting, output truncated |
| Signing | Keystore metadata and profiles | Import, generate, verify | Locked, missing credential, mismatch |
| Devices | Device list and state | Refresh, install, launch | Unauthorized, offline, disconnected |
| Inspector | Logcat and supported debugging tools | Filter, pause, export | No device, high-volume output |
| Releases | Version, Git and release checks | Generate draft, validate | Dirty tree, blocked, ready |
| Settings | Theme, storage, tools, privacy | Save, reset | Invalid setting, unsaved changes |

## Shared interaction requirements
- Persistent navigation and clear current-project context.
- Loading, empty, success, warning and failure states for each data surface.
- Confirmations for destructive operations and project mutations.
- Non-blocking long-running jobs with durable status.
- Error code, concise explanation and expandable diagnostics.
- Keyboard focus, accessible labels and responsive layout.
