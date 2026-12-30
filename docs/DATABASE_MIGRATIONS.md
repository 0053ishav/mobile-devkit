# Database Migrations

## Principles
SQLite schema changes are versioned, ordered, transactional where possible and recoverable. Application startup must never silently discard user data.

## Metadata
Maintain a schema version and migration ledger containing migration ID, version, applied timestamp and checksum. Migrations are immutable once released; corrections use a new migration.

## Execution
1. Acquire an exclusive migration lock.
2. Check database integrity and current schema version.
3. Create a verified backup before risky migrations.
4. Apply the next migration transactionally where supported.
5. Validate expected tables/indexes and integrity.
6. Record successful migration and release lock.

## Failure and recovery
On failure, roll back the transaction where possible, preserve the original database and surface `MIGRATION_FAILED`. Never automatically delete/recreate a corrupt database. Offer recovery using a verified backup and retain the original for diagnostics.

## Data compatibility
Use additive changes where practical. Define how older app versions behave when opening a newer schema; prevent unsafe downgrade writes. Keep credential secrets outside SQLite.

## Testing
Test fresh install, every supported upgrade path, interrupted migration, disk full, locked database, corrupt backup, checksum mismatch and rollback. Verify user data remains intact.
