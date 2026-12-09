# EVIDENTIA Architecture

## System layers

1. **Frontend:** Next.js, React, TypeScript and Tailwind CSS provide the investigator-facing web application.
2. **API and application services:** Python and FastAPI expose APIs and coordinate application workflows.
3. **Database access:** SQLAlchemy handles ORM and SQL operations; Alembic tracks schema migrations.
4. **Relational database:** PostgreSQL is authoritative for structured records, relationships, metadata and permissions.
5. **Object storage:** MinIO stores evidence objects. PostgreSQL stores metadata and object references.
6. **Optional AI retrieval:** Sentence Transformers generate embeddings, Qdrant searches vectors and RAG produces source-grounded summaries.

## Evidence intake flow

1. An authorised investigator submits evidence through the frontend.
2. FastAPI validates the request and authorisation.
3. The backend calculates the initial SHA-256 hash over the original bytes.
4. The backend may compress a storage representation with Zstandard when beneficial.
5. The backend encrypts the stored object using AES-256-GCM.
6. MinIO stores the encrypted object.
7. PostgreSQL records metadata, hash, object reference and audit information.
8. Related database and object-storage operations are coordinated so failures do not silently leave inconsistent records or inaccessible objects.

## Retrieval and verification flow

1. The backend checks the investigator's current permissions.
2. It retrieves the referenced object from MinIO.
3. It authenticates and decrypts the stored data, then decompresses if compression was applied.
4. It recalculates SHA-256 over the restored original bytes.
5. It compares the result with the recorded baseline.
6. It records the retrieval and verification outcome.

## Security boundaries

- The frontend does not connect directly to PostgreSQL or MinIO using privileged credentials.
- Secrets and cryptographic keys are not committed to Git.
- Original evidence is preserved; processing uses distinct working copies and derived objects.
- Audit events and signed checkpoints are separate concepts. ECDSA verifies signed checkpoint contents but does not make the database immutable.
- AI retrieval is optional and always subject to authoritative PostgreSQL permissions.

## Implementation status

This document describes the proposed architecture. Update it when design decisions are implemented or changed.
