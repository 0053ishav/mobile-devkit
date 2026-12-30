# Local data model

SQLite is the initial persistence layer. This is a logical schema proposal; implementation migrations must define exact SQL constraints and indexes.

## Entities

### projects
- `id` — stable UUID.
- `name`
- `root_path`
- `project_kind`
- `package_manager`
- `expo_sdk_version`
- `react_native_version`
- `app_identifier`
- `last_scanned_at`
- `created_at`, `updated_at`

### project_configurations
- `id`
- `project_id`
- `config_key`
- `config_json`
- `created_at`, `updated_at`

### build_profiles
- `id`
- `project_id`
- `name`
- `profile_kind`
- `artifact_kind`
- `gradle_task`
- `environment_id`
- `signing_profile_id`
- `options_json`
- timestamps

### builds
- `id`
- `project_id`
- `profile_id`
- `status`
- `artifact_kind`
- `started_at`, `completed_at`
- `duration_ms`
- `exit_code`
- `log_path`
- `error_category`
- `error_summary`
- `toolchain_snapshot_json`

### artifacts
- `id`
- `build_id`
- `project_id`
- `file_path`
- `artifact_kind`
- `file_size`
- `sha256`
- `package_id`
- `version_name`
- `version_code`
- `signature_status`
- `certificate_fingerprint`
- `created_at`

### signing_profiles
- `id`
- `project_id`
- `name`
- `key_alias`
- `keystore_path`
- `credential_reference`
- `certificate_fingerprint`
- `created_at`, `updated_at`

Passwords and private key material must not be stored in this table.

### environments
- `id`
- `project_id`
- `name`
- `source_path`
- `variable_names_json`
- `created_at`, `updated_at`

Do not store raw secret values in SQLite.

### devices
- `id`
- `adb_serial`
- `display_name`
- `model`
- `android_version`
- `last_seen_at`
- `created_at`

Treat serial identifiers as local device metadata and avoid telemetry collection by default.

### toolchains
- `id`
- `tool_name`
- `executable_path`
- `version`
- `detection_status`
- `last_checked_at`

### preferences
- `key`
- `value_json`
- `updated_at`

## Relationships

- One project has many build profiles, builds, environments and signing profiles.
- One build may produce multiple artifacts.
- One build profile belongs to one project.
- A build may reference a profile snapshot so later profile edits do not rewrite history.
- Devices are local records and may be re-discovered.

## Data lifecycle

- Build metadata persists until user deletes it.
- Logs and artifacts use configurable retention.
- Deleting a project registration must not delete project source files.
- Artifact deletion must clearly identify the file path and require confirmation.
- Database backup and migration strategy is required before schema upgrades.