# EVIDENTIA Database Design

> **Document status:** Logical design baseline — proposed, not yet implemented.
>
> **Project:** Secure Digital Evidence Lifecycle & Provenance Management System  
> **Primary DBMS:** PostgreSQL  
> **Evidence object storage:** MinIO (S3-compatible)

## 1. Purpose

This document defines the logical relational database design for EVIDENTIA. It is prepared to support the DBMS project deliverables: entity identification, ER modelling, relational schema mapping, normalisation through BCNF where applicable, data dictionary, integrity constraints, data population, SQL operations and database objects.

The database is designed around the complete evidence lifecycle: investigation creation, evidence registration, preservation, custody tracking, processing provenance, integrity verification, audit accountability and reporting.

EVIDENTIA is an academic prototype. This design does not claim production forensic certification, guaranteed legal admissibility, source authenticity or tamper-proof operation.

## 2. Approved technology architecture

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS | Investigator-facing web application |
| Backend | Python, FastAPI | APIs, authorisation and lifecycle orchestration |
| ORM / migrations | SQLAlchemy, Alembic | Application data access and schema versioning |
| Relational DBMS | PostgreSQL | Authoritative structured records and relationships |
| Evidence storage | MinIO | Binary evidence objects and exported report files |
| Integrity | SHA-256 | Byte-integrity comparison against a recorded baseline |
| Encryption | AES-256-GCM | Authenticated encryption of stored object representations |
| Compression | Zstandard | Conditional lossless compression |
| Audit signatures | ECDSA P-256 | Sign periodic audit checkpoints |
| Optional retrieval | Sentence Transformers, Qdrant, RAG | Permission-checked semantic discovery and source-grounded summaries |
| Development / testing | Docker, Git, GitHub, Pytest, Playwright | Reproducible development and verification |

PostgreSQL is the source of truth for structured records, permissions, relationships, hashes and lifecycle history. MinIO stores the actual binary objects. PostgreSQL stores references and storage metadata, not the evidence bytes as ordinary relational rows. Qdrant is an optional retrieval index and never replaces PostgreSQL.

## 3. Design scope and principles

The logical model contains 19 core relational tables across six functional groups.

| Group | Module | Tables |
|---|---|---|
| Identity and access | M1 | users, roles, permissions, user_roles, role_permissions |
| Investigation management | M1 | investigations, investigation_members |
| Evidence registry and preservation | M2, M3 | evidence_items, evidence_versions, storage_objects |
| Custody and verification | M4, M6 | custody_events, verification_runs |
| Processing provenance | M5 | processing_jobs, processing_inputs, processing_outputs |
| Audit integrity and reporting | M4, M6 | audit_events, audit_checkpoints, reports, report_evidence |

The design follows these principles:

1. Each table represents one subject or relationship.
2. Primary keys uniquely identify rows; foreign keys enforce relational links.
3. Repeating groups and multi-valued attributes are represented through child or junction tables.
4. Evidence items, immutable evidence versions and physical storage objects are distinct concepts.
5. Processing input/output mappings are the authoritative record of multi-input and multi-output provenance.
6. Custody events and application audit events are separate because they answer different questions.
7. Original evidence bytes are never overwritten by processing.
8. Deactivation, removal and closure should not erase historical evidence or accountability records.
9. Optional M7 must not be required for M1–M6 to operate.
10. The design should be implemented with least-privilege access, parameterised queries and audited state changes.

## 4. Core entity inventory

### 4.1 Identity and access management — M1

- **users:** registered application accounts.
- **roles:** named role definitions.
- **permissions:** individual resource/action permissions.
- **user_roles:** user-to-role assignments.
- **role_permissions:** role-to-permission assignments.

The two junction tables resolve many-to-many relationships without storing lists of roles or permissions in a single column.

### 4.2 Investigation management — M1

- **investigations:** case-level investigation records.
- **investigation_members:** user membership and assignment history for investigations.

Global RBAC roles and investigation-specific membership are separate. A global role does not automatically grant access to every investigation.

### 4.3 Evidence registry and preservation — M2 / M3

- **evidence_items:** logical registered artefacts associated with an investigation.
- **evidence_versions:** immutable content versions of an evidence item, each with its own SHA-256 baseline.
- **storage_objects:** MinIO object references and storage-representation metadata, including compression and encryption details.

An evidence item can represent an acquired original, a working copy or a derived artefact. A new working or derived artefact is registered as its own evidence item. Its provenance is recorded through processing input/output mappings rather than relying on a single-parent field.

### 4.4 Custody and verification — M4 / M6

- **custody_events:** collection, access, transfer, examination and export events concerning evidence.
- **verification_runs:** individual attempts to compare retrieved bytes with a recorded SHA-256 baseline.

### 4.5 Processing provenance — M5

- **processing_jobs:** processing activity, tool, version, configuration, operator and outcome.
- **processing_inputs:** evidence versions consumed by a processing job.
- **processing_outputs:** evidence versions produced by a processing job.

The input/output tables support one-to-many and many-to-many processing relationships. A processing job may consume several evidence versions and create multiple artefacts.

### 4.6 Audit integrity and reporting — M4 / M6

- **audit_events:** application activity records with hash-link metadata.
- **audit_checkpoints:** periodic digests and ECDSA signatures over selected audit history.
- **reports:** report metadata and generation parameters.
- **report_evidence:** exact evidence versions referenced by a report.

Custody history is evidence-centric; audit history is application-activity-centric. They must not be treated as interchangeable.

## 5. Key modelling decisions

### 5.1 Evidence item versus evidence version

An evidence item is the logical artefact registered in an investigation. An evidence version is a specific immutable byte state of that artefact. The item can have multiple versions, and each version has its own content hash, size and media type.

An acquired original, a working copy and a derived output are separate evidence items. This makes it possible to preserve the identity of each artefact while allowing multiple versions of each artefact.

### 5.2 Evidence version versus storage object

A storage object is a physical object representation in MinIO. It is not the evidence item itself. A version may have more than one storage representation, for example a primary object and a separately managed replica. A storage object records its bucket, object key, state, size, compression metadata, encryption algorithm, nonce and external key reference.

The encryption key itself must never be stored in PostgreSQL or MinIO metadata. The key reference identifies the external key-management location or protected development-key record.

### 5.3 Processing lineage

A processing job can have several input versions and several output versions. Processing inputs and outputs are recorded in separate junction tables with an explicit order and hash snapshot.

A derived output must be registered as an evidence item and version before the processing output mapping is completed. This permits lineage queries from a derived artefact back to every input used to create it.

### 5.4 Storage of report exports

Reports are relational records. If an exported report file is persisted, its MinIO object is represented through storage_objects using report_id. A storage object must reference exactly one owner: either an evidence_version_id or a report_id. It cannot represent both at once.

### 5.5 Audit checkpoints

Audit events contain a previous-event reference and hash-link fields. An audit checkpoint records the digest through a selected audit event and its digital signature. ECDSA P-256 verifies the signed checkpoint content; it does not independently make the underlying database immutable.

## 6. Relational schema summary

| Table | Primary key | Important foreign keys |
|---|---|---|
| users | user_id | — |
| roles | role_id | — |
| permissions | permission_id | — |
| user_roles | user_id, role_id | user_id → users; role_id → roles; assigned_by_user_id → users |
| role_permissions | role_id, permission_id | role_id → roles; permission_id → permissions |
| investigations | investigation_id | created_by_user_id → users |
| investigation_members | investigation_member_id | investigation_id → investigations; user_id / assigned_by_user_id → users |
| evidence_items | evidence_id | investigation_id → investigations; collected_by_user_id / registered_by_user_id → users |
| evidence_versions | evidence_version_id | evidence_id → evidence_items; created_by_user_id → users |
| storage_objects | storage_object_id | evidence_version_id → evidence_versions (optional); report_id → reports (optional) |
| custody_events | custody_event_id | evidence_id → evidence_items; evidence_version_id → evidence_versions (optional); actor/from/to users |
| verification_runs | verification_run_id | evidence_version_id → evidence_versions; requested_by_user_id → users |
| processing_jobs | processing_job_id | investigation_id → investigations; initiated_by_user_id → users |
| processing_inputs | processing_job_id, input_order | processing_job_id → processing_jobs; evidence_version_id → evidence_versions |
| processing_outputs | processing_job_id, output_order | processing_job_id → processing_jobs; evidence_version_id → evidence_versions |
| audit_events | audit_event_id | actor_user_id → users (optional); investigation_id / evidence_id optional; previous_event_id self-reference |
| audit_checkpoints | audit_checkpoint_id | through_event_id → audit_events |
| reports | report_id | investigation_id → investigations; generated_by_user_id → users |
| report_evidence | report_id, evidence_version_id | report_id → reports; evidence_version_id → evidence_versions |

The complete column-level definitions and constraints are maintained in [Data Dictionary](DATA_DICTIONARY.md).

## 7. Core relationship and process documentation

- [Relationships between tables](RELATIONSHIPS.md) — cardinalities, foreign-key dependencies and business rules.
- [Entity Relationship Diagram](ERD.md) — conceptual grouping and logical Crow's Foot ERD.
- [Normalisation](NORMALIZATION.md) — functional dependencies and 1NF, 2NF, 3NF and BCNF analysis.
- [SQL Operations and Database Objects](SQL_OPERATIONS.md) — planned PostgreSQL queries, views, procedures, triggers, cursor use and transaction boundaries.

## 8. Database integrity and implementation controls

The physical schema should include:

- Primary keys on all entity tables.
- Foreign keys for all defined relational links.
- Unique constraints for account email, role codes, permission codes and investigation case references.
- Composite primary keys on pure mapping tables.
- Check constraints for controlled status values, non-negative file sizes, hash format and valid event combinations.
- Partial unique indexes where only one active relationship should exist, such as active investigation membership.
- Indexes on foreign-key columns and common investigation/evidence lookup paths.
- Parameterised SQL and least-privilege database accounts.
- Append-only handling for custody and audit history, with corrections represented through new events rather than destructive edits.

## 9. MinIO and PostgreSQL transaction boundary

PostgreSQL transactions cannot make a MinIO object write part of the same ACID transaction. The implementation must therefore coordinate the two systems explicitly.

A suitable academic-prototype pattern is:

1. Validate the request and stage the uploaded object.
2. Calculate the original SHA-256 hash.
3. Create the required storage representation, compressing only when beneficial and encrypting with AES-256-GCM.
4. Upload the object to MinIO under a non-public, unique object key.
5. Commit the evidence item, version, storage reference and audit event in a PostgreSQL transaction.
6. Mark the storage object available only after successful completion.
7. If a failure occurs between the object upload and relational commit, record or detect the orphaned object and reconcile it through a controlled cleanup/recovery process.

This is a coordination pattern, not a claim of a distributed ACID transaction.

## 10. Data population policy

Use synthetic users, investigations, evidence metadata and generated TXT, CSV and JSON evidence samples. Public NIST CFReDS samples may be used only after checking their applicable usage conditions. Never commit private victim data, real case evidence, credentials, encryption keys or unredacted logs.

Seed data should cover normal cases and negative cases, including duplicate content hashes, removed investigation members, failed verification, multiple processing inputs, multiple processing outputs and reports referencing exact evidence versions.

## 11. Implementation status

This file describes the proposed logical design. It is not evidence that the schema or application has been implemented. Physical DDL, Alembic migrations, SQL objects, sample data and test results must be added and verified in their respective implementation stages.

## 12. Academic submission alignment

This documentation is structured to support the DBMS course requirements for:

- Entity identification and ER modelling with keys and cardinalities.
- ER-to-relational mapping.
- Functional-dependency analysis and normalisation up to BCNF where applicable.
- Data dictionary, field types and integrity constraints.
- Meaningful data population.
- Multi-table joins, nested queries, set operations and aggregation.
- Views, stored procedures/functions, cursors and triggers.
- Security, testing and reporting.

The final submission must include actual schema scripts, populated test data, executed query evidence and test results once those implementation tasks are completed.
