# EVIDENTIA Logical Entity Relationship Diagram

> **Status:** Proposed logical ERD for the 19-table core relational model. The diagram must be kept in sync with DATA_DICTIONARY.md and the eventual Alembic migrations.

## 1. Diagram scope

The ERD contains the six core modules M1–M6. Optional M7 uses Sentence Transformers and Qdrant as a separate retrieval index; it is not a dependency of the core relational schema.

The diagram uses Crow's Foot notation:

- || = exactly one
- o| = zero or one
- o{ = zero or many
- |{ = one or many

The detailed attributes, PostgreSQL data types and constraints are in [Data Dictionary](DATA_DICTIONARY.md).

## 2. Full logical ERD

~~~mermaid
erDiagram
    USERS {
        UUID user_id PK
        VARCHAR full_name
        VARCHAR email UK
        TEXT password_hash
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    ROLES {
        BIGINT role_id PK
        VARCHAR role_code UK
        VARCHAR role_name UK
        TEXT description
    }

    PERMISSIONS {
        BIGINT permission_id PK
        VARCHAR permission_code UK
        VARCHAR resource
        VARCHAR action
    }

    USER_ROLES {
        UUID user_id PK, FK
        BIGINT role_id PK, FK
        UUID assigned_by_user_id FK
        TIMESTAMPTZ assigned_at
    }

    ROLE_PERMISSIONS {
        BIGINT role_id PK, FK
        BIGINT permission_id PK, FK
    }

    INVESTIGATIONS {
        UUID investigation_id PK
        VARCHAR case_reference UK
        VARCHAR title
        VARCHAR status
        VARCHAR priority
        UUID created_by_user_id FK
        TIMESTAMPTZ created_at
    }

    INVESTIGATION_MEMBERS {
        UUID investigation_member_id PK
        UUID investigation_id FK
        UUID user_id FK
        VARCHAR membership_type
        UUID assigned_by_user_id FK
        TIMESTAMPTZ joined_at
        TIMESTAMPTZ removed_at
    }

    EVIDENCE_ITEMS {
        UUID evidence_id PK
        UUID investigation_id FK
        VARCHAR evidence_reference
        VARCHAR item_name
        VARCHAR item_type
        VARCHAR source_type
        UUID registered_by_user_id FK
    }

    EVIDENCE_VERSIONS {
        UUID evidence_version_id PK
        UUID evidence_id FK
        INTEGER version_number
        CHAR content_sha256
        BIGINT file_size_bytes
        UUID created_by_user_id FK
        TIMESTAMPTZ created_at
    }

    STORAGE_OBJECTS {
        UUID storage_object_id PK
        UUID evidence_version_id FK
        UUID report_id FK
        VARCHAR bucket_name
        VARCHAR object_key
        VARCHAR compression_algorithm
        VARCHAR encryption_algorithm
        BYTEA encryption_nonce
        CHAR stored_object_sha256
    }

    CUSTODY_EVENTS {
        UUID custody_event_id PK
        UUID evidence_id FK
        UUID evidence_version_id FK
        VARCHAR event_type
        UUID actor_user_id FK
        UUID from_user_id FK
        UUID to_user_id FK
        TIMESTAMPTZ event_at
    }

    VERIFICATION_RUNS {
        UUID verification_run_id PK
        UUID evidence_version_id FK
        UUID requested_by_user_id FK
        CHAR expected_sha256
        CHAR calculated_sha256
        VARCHAR result
        TIMESTAMPTZ started_at
    }

    PROCESSING_JOBS {
        UUID processing_job_id PK
        UUID investigation_id FK
        VARCHAR operation_name
        VARCHAR tool_name
        VARCHAR tool_version
        UUID initiated_by_user_id FK
        VARCHAR status
    }

    PROCESSING_INPUTS {
        UUID processing_job_id PK, FK
        SMALLINT input_order PK
        UUID evidence_version_id FK
        CHAR input_sha256_snapshot
    }

    PROCESSING_OUTPUTS {
        UUID processing_job_id PK, FK
        SMALLINT output_order PK
        UUID evidence_version_id FK, UK
        CHAR output_sha256_snapshot
    }

    AUDIT_EVENTS {
        UUID audit_event_id PK
        BIGINT sequence_number UK
        UUID actor_user_id FK
        UUID investigation_id FK
        UUID evidence_id FK
        VARCHAR action_code
        UUID previous_event_id FK
        CHAR previous_event_hash
        CHAR event_hash UK
    }

    AUDIT_CHECKPOINTS {
        UUID audit_checkpoint_id PK
        BIGINT checkpoint_number UK
        UUID through_event_id FK, UK
        CHAR checkpoint_hash
        BYTEA signature
        VARCHAR signing_key_reference
    }

    REPORTS {
        UUID report_id PK
        UUID investigation_id FK
        UUID generated_by_user_id FK
        VARCHAR report_type
        VARCHAR output_format
        VARCHAR status
        CHAR content_sha256
    }

    REPORT_EVIDENCE {
        UUID report_id PK, FK
        UUID evidence_version_id PK, FK
        SMALLINT display_order
        TEXT inclusion_reason
    }

    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : mapped

    USERS ||--o{ INVESTIGATIONS : creates
    INVESTIGATIONS ||--o{ INVESTIGATION_MEMBERS : includes
    USERS ||--o{ INVESTIGATION_MEMBERS : joins
    USERS ||--o{ INVESTIGATION_MEMBERS : assigns

    INVESTIGATIONS ||--o{ EVIDENCE_ITEMS : contains
    USERS ||--o{ EVIDENCE_ITEMS : registers
    USERS o|--o{ EVIDENCE_ITEMS : collects
    EVIDENCE_ITEMS ||--|{ EVIDENCE_VERSIONS : has
    EVIDENCE_VERSIONS ||--o{ STORAGE_OBJECTS : stored_as

    EVIDENCE_ITEMS ||--o{ CUSTODY_EVENTS : tracked_by
    EVIDENCE_VERSIONS o|--o{ CUSTODY_EVENTS : version_context
    USERS ||--o{ CUSTODY_EVENTS : performs
    USERS o|--o{ CUSTODY_EVENTS : prior_custodian
    USERS o|--o{ CUSTODY_EVENTS : next_custodian

    EVIDENCE_VERSIONS ||--o{ VERIFICATION_RUNS : checked_by
    USERS ||--o{ VERIFICATION_RUNS : requests

    INVESTIGATIONS ||--o{ PROCESSING_JOBS : contains
    USERS ||--o{ PROCESSING_JOBS : initiates
    PROCESSING_JOBS ||--o{ PROCESSING_INPUTS : consumes
    EVIDENCE_VERSIONS ||--o{ PROCESSING_INPUTS : used_as_input
    PROCESSING_JOBS ||--o{ PROCESSING_OUTPUTS : produces
    EVIDENCE_VERSIONS ||--o| PROCESSING_OUTPUTS : generated_by

    USERS o|--o{ AUDIT_EVENTS : acts
    INVESTIGATIONS o|--o{ AUDIT_EVENTS : context
    EVIDENCE_ITEMS o|--o{ AUDIT_EVENTS : context
    AUDIT_EVENTS ||--o| AUDIT_EVENTS : previous_event
    AUDIT_EVENTS ||--o| AUDIT_CHECKPOINTS : checkpointed

    INVESTIGATIONS ||--o{ REPORTS : has
    USERS ||--o{ REPORTS : generates
    REPORTS ||--o{ REPORT_EVIDENCE : includes
    EVIDENCE_VERSIONS ||--o{ REPORT_EVIDENCE : cited_in
    REPORTS ||--o{ STORAGE_OBJECTS : exported_as
~~~

## 3. Important constraints not fully expressed by ER notation

1. storage_objects has two optional owner foreign keys, but a CHECK constraint requires exactly one of evidence_version_id and report_id to be populated.
2. custody_events stores evidence_id and optional evidence_version_id. A composite foreign key ensures that the selected version belongs to the same evidence item.
3. investigation_members uses a partial unique index for active membership: one active row per investigation/user pair, while retaining removed membership rows.
4. processing_outputs has a unique evidence_version_id so a version has at most one producing processing job.
5. audit_events.previous_event_id is a self-reference. A controlled append operation and a unique non-NULL predecessor index maintain a single successor per event for the proposed linear audit chain.
6. report_evidence links exact evidence versions, not only logical evidence items.
7. A storage object may represent either an evidence version or a report export, never both.

## 4. Simplified conceptual ERD

~~~mermaid
flowchart TD
    A["Identity and Access (M1)"] --> B["Investigation Management (M1)"]
    B --> C["Evidence Registry (M2)"]
    C --> D["Evidence Preservation (M3)"]
    D --> E["Custody and Audit (M4)"]
    D --> F["Processing Provenance (M5)"]
    D --> G["Verification and Reporting (M6)"]
    F --> G
    E --> G
    H["Optional M7: Qdrant / RAG"] -.-> C
    H -.-> G
~~~

M7 is optional. Search results from M7 must be re-authorised against PostgreSQL records before display.

## 5. Diagram maintenance

When an entity, key, relationship or cardinality changes:

1. Update DATA_DICTIONARY.md.
2. Update the logical ERD in this file.
3. Update RELATIONSHIPS.md.
4. Update NORMALIZATION.md if a functional dependency or candidate key changes.
5. Update the physical SQL/Alembic migration in the implementation stage.
6. Include the reason for the design change in the associated GitHub pull request.
