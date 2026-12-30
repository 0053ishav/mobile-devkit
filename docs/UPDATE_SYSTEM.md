# Update System

## Goals
Authentic, tamper-resistant updates with clear user control and recovery.

## Verification
Use signed update metadata and signed artifacts. Verify signature, product identity, version and platform before installation; HTTPS alone is insufficient. Reject tampered or downgraded packages.

## UX
Show current/available version, release notes, size and restart needs. Disclose update-check policy and provide user control. No silent installation without a future explicit setting and security review.

## Recovery
Preserve a recoverable prior version where feasible. Never blindly roll back user-data migrations; design forward-compatible migrations and backups. Verification failure must leave the current installation intact.

## Privacy and tests
Send minimum version/platform metadata. Test tampering, key rotation, interrupted downloads, disk space, install/restart failure, downgrade and migration recovery.