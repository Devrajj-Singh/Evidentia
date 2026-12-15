# EVIDENTIA — Project Overview

**Secure Digital Evidence Lifecycle & Provenance Management System**

**Tagline:** Preserve. Verify. Trace. Trust.

## 1. Project summary

EVIDENTIA is an academic, database-centric prototype for registering, preserving, verifying, managing and documenting digital evidence throughout its forensic lifecycle.

It focuses on connecting evidence intake, integrity verification, protected storage, custody accountability, processing provenance, derived-file lineage and evidence-linked reporting through a structured relational workflow.

## 2. Problem statement

Digital forensic investigations involve collecting, preserving, examining and documenting evidence from multiple digital sources. Maintaining consistent evidence provenance, integrity verification, secure storage, chain-of-custody accountability and reproducible processing across the complete evidence lifecycle is an operational challenge.

## 3. Core modules

1. **User & Investigation Management** — users, roles, investigations, assignments and permissions.
2. **Evidence Registry & Intake** — evidence registration, acquisition metadata and initial SHA-256 fingerprint.
3. **Secure Evidence Preservation** — protected storage, authenticated encryption and lossless compression when beneficial.
4. **Custody & Audit Management** — records collection, access, transfer, examination and export events.
5. **Processing Provenance & Lineage** — tracks working copies, derived files, tools, versions, configurations and input-output relationships.
6. **Verification & Evidence Reporting** — integrity and audit checks, evidence inventories, custody histories and processing reports.

**Optional M7 — Intelligent Evidence Retrieval:** semantic retrieval and source-grounded summaries using embeddings, Qdrant and RAG. The six core modules must function without this extension.

## 4. Proposed technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS | Investigator-facing web application |
| Backend | Python, FastAPI | APIs, business logic and evidence workflows |
| Database access | SQLAlchemy, Alembic | ORM operations and schema migrations |
| Primary DBMS | PostgreSQL | Authoritative relational records |
| Evidence storage | MinIO (S3-compatible) | Original, working and derived evidence objects |
| Security | SHA-256, AES-256-GCM, ECDSA P-256 | Integrity fingerprints, authenticated encryption and signed audit checkpoints |
| Compression | Zstandard | Conditional lossless compression |
| Optional AI | Sentence Transformers, Qdrant, RAG | Semantic retrieval and source-grounded summaries |
| Development | Docker, Git, GitHub | Repeatable environments and collaboration |
| Testing | Pytest, Playwright | Backend and browser workflow testing |

## 5. Architectural principles

- PostgreSQL is the authoritative source for structured records and access-control decisions.
- MinIO stores evidence objects; PostgreSQL stores metadata, hashes and storage references.
- Original evidence is preserved and never overwritten by processing.
- SHA-256 is used for byte-integrity comparison against a recorded baseline; it does not independently establish source authenticity.
- AES-256-GCM provides authenticated encryption. Encryption keys and nonces require secure lifecycle management.
- Zstandard compression is applied only when it provides a worthwhile reduction.
- ECDSA P-256 signs periodic audit checkpoints; signatures help verify signed checkpoint contents but do not make the entire database immutable.
- Qdrant is an optional retrieval index, not a replacement for PostgreSQL. Results must be checked against current permissions before being returned.
- The six core modules must operate independently of the AI extension.

## 6. Academic scope

EVIDENTIA is an academic prototype for demonstrating database design, evidence lifecycle workflows, security controls and traceability. It is not a production law-enforcement platform and does not guarantee legal admissibility.

## 7. Team

- **Devraj Singh** — Project Coordinator & Integration Lead; architecture, GitHub, integration, overall project security, testing and documentation.
- **Fairy Singh** — Frontend development; user interface, dashboards, forms and frontend integration.
- **Devansh Behal** — Backend and database development; APIs, PostgreSQL schema, data access, storage workflows and backend testing.

## 8. Development status

The repository is being established. Technologies and modules listed above are proposed project decisions; implementation status should be updated as features are developed and tested.


## 9. Database design documentation

The detailed relational database design is maintained separately in the repository:

- [Database design index](database/README.md)
- [Data dictionary](database/DATA_DICTIONARY.md)
- [Relationships between tables](database/RELATIONSHIPS.md)
- [Logical ER diagram](database/ERD.md)
- [Normalisation analysis](database/NORMALIZATION.md)
- [SQL operations and database objects](database/SQL_OPERATIONS.md)
- [Synthetic data population plan](database/DATA_POPULATION.md)

These pages describe the proposed logical design. Physical PostgreSQL schema scripts, Alembic migrations, populated data and executed tests will be marked separately when implemented.
