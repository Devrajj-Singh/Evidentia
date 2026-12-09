# EVIDENTIA

<p align="center">
  <strong>Secure Digital Evidence Lifecycle &amp; Provenance Management System</strong><br/>
  <em>Preserve. Verify. Trace. Trust.</em>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Devrajj-Singh/Evidentia?style=flat-square" alt="MIT License"/></a>
  <img src="https://img.shields.io/badge/project-academic%20prototype-6f42c1?style=flat-square" alt="Academic prototype"/>
  <img src="https://img.shields.io/badge/status-foundation%20setup-orange?style=flat-square" alt="Foundation setup"/>
</p>

> [!IMPORTANT]
> EVIDENTIA is an academic prototype. It is not a production law-enforcement platform and does not guarantee legal admissibility. Capabilities described as planned are not necessarily implemented.

## At a glance

EVIDENTIA is a database-centric platform concept for registering, preserving, verifying, managing and documenting digital evidence throughout its forensic lifecycle. It connects evidence intake, integrity verification, protected storage, chain-of-custody accountability, processing provenance, derived-file lineage and evidence-linked reporting.

| Project area | Scope |
|---|---|
| Core system | Six evidence-lifecycle modules (M1–M6) |
| Optional extension | M7 — Intelligent Evidence Retrieval |
| System of record | PostgreSQL |
| Evidence object storage | MinIO |
| Application | Next.js frontend and FastAPI backend |
| Current stage | Repository foundation and architecture documentation |

## Documentation

| Guide | What it covers |
|---|---|
| [Project overview](docs/PROJECT_OVERVIEW.md) | Problem statement, objectives, modules, stack and scope |
| [System architecture](docs/architecture/ARCHITECTURE.md) | Components, trust boundaries, intake and verification flows |
| [Documentation index](docs/README.md) | Complete guide to project documentation |
| [Development workflow](docs/DEVELOPMENT_WORKFLOW.md) | Issues, branches, commits, pull requests and releases |
| [Contributing](CONTRIBUTING.md) | Team responsibilities and contributor rules |
| [Commit convention](docs/COMMIT_CONVENTION.md) | Commit types, scopes and examples |
| [Branch protection](docs/BRANCH_PROTECTION.md) | Live branch status and intended protection policy |
| [Security policy](SECURITY.md) | Vulnerability reporting and evidence-handling rules |

## Core modules

| ID | Module | Responsibility |
|---|---|---|
| M1 | User & Investigation Management | Users, roles, investigations, assignments and permissions |
| M2 | Evidence Registry & Intake | Evidence registration, acquisition metadata and initial SHA-256 fingerprint |
| M3 | Secure Evidence Preservation | Protected storage, authenticated encryption and beneficial lossless compression |
| M4 | Custody & Audit Management | Collection, access, transfer, examination and export records |
| M5 | Processing Provenance & Lineage | Working copies, derived files, tools, versions, configurations and input-output relationships |
| M6 | Verification & Evidence Reporting | Integrity checks, audit verification, inventories and reports |

**Optional M7 — Intelligent Evidence Retrieval:** Sentence Transformers, Qdrant and Retrieval-Augmented Generation (RAG). The six core modules must operate independently of M7.

## System architecture

![EVIDENTIA system architecture](docs/assets/evidentia-system-architecture.svg)

The backend coordinates authoritative relational records and evidence-object operations. PostgreSQL stores structured records, permissions, metadata, hashes and object references; MinIO stores evidence objects. Qdrant is an optional retrieval index and does not replace PostgreSQL.

See the [architecture guide](docs/architecture/ARCHITECTURE.md) for intake, retrieval, verification and security-boundary flows.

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

## Integrity and security model

| Control | Intended use | Important boundary |
|---|---|---|
| SHA-256 | Compare file bytes with a recorded baseline | Does not independently prove source authenticity |
| AES-256-GCM | Authenticated encryption of stored evidence | Requires secure key management and unique nonces |
| Zstandard | Lossless compression when beneficial | Original evidence bytes are never overwritten |
| ECDSA P-256 | Sign periodic audit checkpoints | Does not make the entire database immutable |
| PostgreSQL authorisation | Enforce access to records and evidence workflows | AI retrieval results must be checked against current permissions |

> [!WARNING]
> Use synthetic test files and sanitised logs only. Never commit real case evidence, personal information, credentials, private keys or encryption keys.

## Repository layout

```text
Evidentia/
├── .github/             # Issue forms, PR template and repository automation
├── ai-extension/        # Optional M7 retrieval extension
├── backend/              # FastAPI application and services
├── database/             # PostgreSQL schema, migrations and seed data
├── docs/
│   ├── architecture/     # Architecture documentation
│   └── assets/           # Documentation diagrams and images
├── frontend/             # Next.js web application
├── infrastructure/      # Local development and deployment configuration
├── storage/              # Evidence object-storage integration
├── .env.example
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

Directories describe the planned organisation; a directory or technology mention does not imply that its component is already implemented.

## Development status

<kbd>FOUNDATION SETUP</kbd>

The repository structure, initial project documentation and collaboration conventions are being established. Architecture and technology decisions are documented before application implementation. Module status, setup instructions, diagrams and test evidence should be updated as features are built and verified.

## Team

| Member | Responsibility |
|---|---|
| **Devraj Singh** | Project Coordinator & Integration Lead — architecture, repository, integration, overall project security, testing and documentation |
| **Fairy Singh** | Frontend development — interface, dashboards, forms and frontend integration |
| **Devansh Behal** | Backend and database development — APIs, PostgreSQL schema, storage workflows and backend testing |

## Collaboration

- Normal feature and documentation pull requests target `develop`.
- `main` is reserved for reviewed stable releases.
- Contributors should follow the [development workflow](docs/DEVELOPMENT_WORKFLOW.md) and [contribution guidelines](CONTRIBUTING.md).
- Report vulnerabilities using the process in [SECURITY.md](SECURITY.md).

## License

This project is licensed under the [MIT License](LICENSE).
