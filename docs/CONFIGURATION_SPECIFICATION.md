# Configuration Specification

## Configuration domains
- Application settings: theme, UI preferences, log retention and global tool paths.
- Project settings: detected project metadata, selected profiles and project-specific overrides.
- Environment profiles: named key/value sets used for selected workflows.
- Runtime state: temporary process/session data; not treated as durable user preference.

## Precedence
For a given setting, use explicit operation override → project setting → application setting → safe built-in default. Environment variables are resolved separately and documented per tool. Never silently inherit arbitrary secrets from the parent process.

## Validation
Each setting has a typed schema, allowed range/enum, default and migration behaviour. Invalid persisted values are reported and safely defaulted only when doing so cannot change a build's meaning.

## Environment files
Preview changes before writing. Preserve unknown keys and comments where practical. Mask secret-looking values. Warn that values embedded into client bundles, including Expo public variables, are public to app users.

## Persistence and security
Persist non-secret preferences in SQLite or application-owned config. Store secret values in OS-protected credential storage and keep opaque references only. Do not sync secrets.

## Tests
Cover precedence, invalid values, project removal, profile switching, missing environment files, duplicate keys, encoding, comments and secret redaction.
