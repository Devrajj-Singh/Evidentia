# EVIDENTIA

**Secure Digital Evidence Lifecycle & Provenance Management System**  
*Preserve. Verify. Trace. Trust.*

EVIDENTIA is an academic, database-centric prototype for registering, preserving, verifying, managing and documenting digital evidence throughout its forensic lifecycle.

The project connects evidence intake, integrity verification, protected storage, chain-of-custody accountability, processing provenance, derived-file lineage and evidence-linked reporting through a structured relational workflow.

> **Scope:** EVIDENTIA is an academic prototype. It is not a production law-enforcement platform and does not guarantee legal admissibility.

## Core modules

| Module | Name | Responsibility |
|---|---|---|
| M1 | User & Investigation Management | Users, roles, investigations, assignments and permissions |
| M2 | Evidence Registry & Intake | Evidence registration, acquisition metadata and initial SHA-256 fingerprint |
| M3 | Secure Evidence Preservation | Protected storage, authenticated encryption and beneficial lossless compression |
| M4 | Custody & Audit Management | Collection, access, transfer, examination and export records |
| M5 | Processing Provenance & Lineage | Working copies, derived files, tools, versions, configurations and input-output relationships |
| M6 | Verification & Evidence Reporting | Integrity checks, audit verification, inventories and reports |

**Optional M7 – Intelligent Evidence Retrieval:** Sentence Transformers, Qdrant and Retrieval-Augmented Generation (RAG). The six core modules must operate independently of M7.

## Technology stack

| Layer | Technology | Purpose |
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

## High-level architecture

```text
Investigator
    |
    v
Next.js + React + TypeScript
    |
    v
Python + FastAPI
    |
    +---- SQLAlchemy / Alembic ----> PostgreSQL
    |                                (relational source of truth)
    |
    +---- Object-storage client ---> MinIO
    |                                (evidence files)
    |
    +---- Optional retrieval ------> Sentence Transformers
                                     -> Qdrant
                                     -> RAG
```

PostgreSQL stores structured records, metadata, hashes, permissions and storage references. MinIO stores actual evidence objects. Qdrant is an optional retrieval index and does not replace PostgreSQL.

## Repository layout

```text
Evidentia/
├── frontend/          # Next.js web application
├── backend/           # FastAPI application and services
├── database/          # Schema, migrations and seed data
├── storage/           # Object-storage integration and documentation
├── ai-extension/      # Optional embeddings, retrieval and RAG
├── infrastructure/    # Docker and local development configuration
├── docs/              # Requirements, architecture, research and diagrams
├── .github/           # Issue and pull-request templates, workflows
├── .env.example       # Example configuration; no real secrets
├── .gitignore
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

Directories and components will be populated as implementation progresses. A planned directory does not imply that its component is already implemented.

## Team

| Member | Role |
|---|---|
| Devraj Singh | Project Coordinator & Integration Lead; architecture, repository, integration, overall project security, testing and documentation |
| Fairy Singh | Frontend development and frontend integration |
| Devansh Behal | Backend and database development |

## Development status

The repository is in its initial setup stage. Architecture and technology choices are being documented before implementation. Module status, setup instructions and test evidence will be updated as features are developed and verified.

## Important integrity and security notes

- SHA-256 comparisons establish whether file bytes match a recorded baseline; they do not independently prove source authenticity.
- AES-256-GCM requires careful key and nonce management.
- Zstandard compression is applied only when beneficial; original evidence bytes must never be overwritten.
- ECDSA signatures verify signed audit checkpoints; they do not make the entire database immutable.
- Evidence access and AI retrieval results must be checked against current authorisation rules.

See [Project Overview](docs/PROJECT_OVERVIEW.md), [Architecture](docs/architecture/ARCHITECTURE.md), [Contributing](CONTRIBUTING.md) and [Security Policy](SECURITY.md).


## Collaboration and repository protection

- [Branch protection policy](docs/BRANCH_PROTECTION.md) — required pull-request workflow for `main) and `develop`.
- [Contribution guidelines](CONTRIBUTING.md) — branch naming, review and commit conventions.
- [Security policy](SECURITY.md) — handling vulnerabilities, secrets and evidence data.

GitHub issue forms are available for bug reports, feature requests and project tasks. Public issues must never contain real evidence, personal information, credentials or private keys.


## Contributing and Git workflow

Please read these before making changes:

- [Contributing guidelines](CONTRIBUTING.md)
- [Development and pull request workflow](docs/DEVELOPMENT_WORKFLOW.md)
- [Commit message convention](docs/COMMIT_CONVENTION.md)
- [Branch protection policy](docs/BRANCH_PROTECTION.md)
- [Security policy](SECURITY.md)

Normal feature pull requests target `develop`. The `main` branch is reserved for reviewed stable releases.
