# EVIDENTIA Architecture

> [!NOTE]
> This document describes the **proposed architecture** for the academic prototype. Update component status and diagrams as implementation is completed and verified.

## Architecture at a glance

![EVIDENTIA system architecture](../assets/evidentia-system-architecture.svg)

The system is divided into an investigator-facing frontend, an API/application layer, authoritative relational storage, evidence-object storage and an optional retrieval extension.

## System layers

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS | Investigator-facing web application |
| API and application services | Python, FastAPI | Request validation, authorisation and lifecycle orchestration |
| Database access | SQLAlchemy, Alembic | ORM operations and schema migrations |
| Relational database | PostgreSQL | Authoritative records, relationships, metadata and permissions |
| Object storage | MinIO | Original, working and derived evidence objects |
| Optional AI retrieval | Sentence Transformers, Qdrant, RAG | Semantic retrieval and source-grounded summaries |

## Evidence intake flow

The intended intake sequence is:

```mermaid
flowchart TD
    A["Authorised investigator submits evidence"] --> B["Frontend sends upload request"]
    B --> C["FastAPI validates request and permissions"]
    C --> D["Calculate SHA-256 over original bytes"]
    D --> E{"Compression beneficial?"}
    E -- Yes --> F["Create lossless Zstandard representation"]
    E -- No --> G["Keep uncompressed representation"]
    F --> H["Encrypt stored representation with AES-256-GCM"]
    G --> H
    H --> I["Store encrypted object in MinIO"]
    I --> J["Record metadata, baseline hash, object reference and audit event in PostgreSQL"]
    J --> K["Confirm intake result"]
```

The original evidence bytes remain the logical reference for integrity verification. Compression is optional and lossless; it must never replace or alter the original evidence content. Database and object-storage operations must be coordinated so failures do not silently leave inconsistent records or inaccessible objects.

## Retrieval and verification flow

```mermaid
flowchart TD
    A["Investigator requests evidence"] --> B["Backend checks current permissions"]
    B --> C["Retrieve referenced object from MinIO"]
    C --> D["Authenticate and decrypt AES-256-GCM"]
    D --> E{"Was compression applied?"}
    E -- Yes --> F["Decompress losslessly"]
    E -- No --> G["Use restored original bytes"]
    F --> H["Recalculate SHA-256"]
    G --> H
    H --> I["Compare with recorded baseline hash"]
    I --> J["Record verification outcome and audit event"]
```

A matching hash demonstrates byte equality with the recorded baseline. It does not independently establish who created the source file or whether the baseline itself was trustworthy.

## Security boundaries

- The frontend must not connect directly to PostgreSQL or MinIO using privileged credentials.
- The backend checks authorisation for every protected record and evidence-object operation.
- Secrets and cryptographic keys are not committed to Git or stored alongside encrypted evidence objects.
- AES-256-GCM requires secure key lifecycle management and unique nonces for each encryption under a given key.
- Original evidence is preserved; examination and processing use distinct working copies and derived objects.
- Audit events and signed checkpoints are separate concepts. ECDSA P-256 verifies signed checkpoint contents but does not make the database immutable.
- Optional AI retrieval is not an authority for evidence authenticity or forensic conclusions. Re-check current PostgreSQL permissions before returning any retrieved content.

## Data ownership

| Data | Authoritative location |
|---|---|
| Users, roles and investigations | PostgreSQL |
| Evidence metadata and baseline hashes | PostgreSQL |
| Custody, audit and processing lineage | PostgreSQL |
| Object bytes for original, working and derived evidence | MinIO |
| Vector embeddings and retrieval index (optional) | Qdrant, with references to authoritative PostgreSQL records |

## Implementation status

The diagram and flows describe the intended design, not proof of completed implementation. Update this page when APIs, schema, storage workflows, security controls or module boundaries change.
