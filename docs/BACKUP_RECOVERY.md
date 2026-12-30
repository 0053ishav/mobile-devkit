# Backup and Recovery

## Data classes
SQLite database/migration ledger, preferences/configuration, logs/artifact metadata, user-managed signing keys and source projects. Source projects remain outside application backup by default.

## Backup
Offer explicit versioned database/config backups with integrity checks and a clear inclusion/exclusion list. Never silently copy keystores or secrets into ordinary backups.

## Credentials
Signing keys require a separate secure user-managed backup process and fingerprint verification. Never claim backup success unless verified.

## Recovery
Stop jobs safely; preserve original DB/logs; verify checksum/schema; restore to a temporary location; validate integrity/migration compatibility; ask before replacing active data.

## Failure and tests
Handle corruption, interrupted backup, disk full, incompatible schema, missing credential references and lost keystore. Never auto-create replacement signing keys. Test restore across versions and data integrity.