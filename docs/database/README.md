# EVIDENTIA Database Documentation

This folder contains the logical database design and the academic DBMS design deliverables for EVIDENTIA.

> **Status:** Proposed logical design. Physical DDL, Alembic migrations, populated data and executed tests are separate implementation deliverables.

## Start here

| Order | Document | Purpose |
|---|---|---|
| 1 | [Database Design](DATABASE_DESIGN.md) | Scope, stack, core entities, modelling decisions and academic alignment |
| 2 | [Data Dictionary](DATA_DICTIONARY.md) | All 19 tables, columns, PostgreSQL types and constraints |
| 3 | [Relationships](RELATIONSHIPS.md) | Foreign keys, cardinalities, junction tables and business rules |
| 4 | [ER Diagram](ERD.md) | Conceptual flow and full logical Crow's Foot ERD |
| 5 | [Normalisation](NORMALIZATION.md) | Functional dependencies, candidate keys, 1NF, 2NF, 3NF and BCNF |
| 6 | [SQL Operations](SQL_OPERATIONS.md) | Query examples, views, procedures/functions, triggers, cursor and indexing plan |
| 7 | [Data Population](DATA_POPULATION.md) | Synthetic seed-data plan and expected test coverage |

## Database groups

| Group | Modules | Tables |
|---|---|---|
| Identity and access | M1 | users, roles, permissions, user_roles, role_permissions |
| Investigation management | M1 | investigations, investigation_members |
| Evidence registry and preservation | M2, M3 | evidence_items, evidence_versions, storage_objects |
| Custody and verification | M4, M6 | custody_events, verification_runs |
| Processing provenance | M5 | processing_jobs, processing_inputs, processing_outputs |
| Audit integrity and reporting | M4, M6 | audit_events, audit_checkpoints, reports, report_evidence |

## Diagram source

- [Logical ERD source](diagrams/EVIDENTIA_LOGICAL_ERD.mmd)

The ERD is also embedded in ERD.md so GitHub can render it directly.

## Modelling conventions

- PostgreSQL is the authoritative relational DBMS.
- MinIO stores evidence/report objects; PostgreSQL stores metadata and object references.
- M1–M6 form the core system. M7 is optional and uses a separate Qdrant retrieval index.
- Use synthetic data only.
- Do not label proposed design elements as implemented.
- Update the data dictionary, relationships, ERD and normalisation analysis together when a model change is approved.
