# Evidence Storage

Planned storage: MinIO using its S3-compatible API.

The storage layer manages original evidence objects, working copies and derived outputs. PostgreSQL stores metadata, hashes, object references and lifecycle relationships.

Requirements: restrict object access through backend authorisation; preserve originals; use distinct identities for working and derived files; compress only when beneficial; encrypt before storage; keep keys outside the evidence bucket and repository; and record storage and processing actions.

Use synthetic test files only during development.
