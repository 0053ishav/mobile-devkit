# Plugin Architecture

**Status: Planned — no third-party plugin execution is authorized in the initial release.**

## Goals
Allow future extension without weakening the local security model or destabilizing core workflows.

## Initial boundary
The first release uses internal Rust traits/adapters for build, device, VCS, inspector and publishing providers. These are implementation abstractions, not a public plugin API.

## Future plugin model
A public plugin system requires a separate threat model and versioned manifest defining identity, publisher, version, compatibility, capabilities, entrypoint and integrity metadata. Plugins must declare least-privilege permissions.

## Permissions
Potential capabilities include read project metadata, read selected files, start approved tool operations, access device metadata and network access. File writes, arbitrary process execution, credentials and network access must be separately permissioned and user-visible.

## Isolation and trust
Do not load untrusted native code in-process. Evaluate process isolation, signed packages, publisher trust, revocation and update integrity before implementation. No plugin receives signing secrets directly.

## Lifecycle
Install, enable, disable, update and uninstall must be explicit and auditable. Compatibility failures must disable safely without corrupting core data.

## Acceptance gate
Do not ship public plugins until a security review, permission UX, compatibility policy, signing/distribution, sandbox strategy and malicious-plugin tests are approved.
