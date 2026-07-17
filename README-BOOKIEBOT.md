# BookieBot GRDB + SQLCipher fork

Remote SPM fork of [groue/GRDB.swift](https://github.com/groue/GRDB.swift) **7.11.1** with
`Package.swift` configured for [SQLCipher.swift](https://github.com/sqlcipher/SQLCipher.swift).

Used by [bookiebot-app](https://github.com/brianjames-dev/bookiebot-app) so GRDB sources are not vendored in-tree.

## What changed vs upstream

- Depends on `sqlcipher/SQLCipher.swift` (binary xcframework).
- Defines `SQLITE_HAS_CODEC` + `SQLCipher`.
- Links GRDB against `SQLCipher` + `GRDBSQLCipher` instead of system SQLite.
- Omits GRDB test targets (app tests cover encryption open paths).

## Tags

- `v7.11.1-sqlcipher` — GRDB 7.11.1 + SQLCipher SPM wiring

## Upgrade path

1. Fetch a newer upstream tag into this repo (or re-clone and re-apply).
2. Re-apply the SQLCipher block in `Package.swift` (upstream comments `GRDB+SQLCipher`).
3. Tag `vX.Y.Z-sqlcipher` and push.
4. In bookiebot-app, bump the remote package pin / resolve, then run BookieApp tests.
