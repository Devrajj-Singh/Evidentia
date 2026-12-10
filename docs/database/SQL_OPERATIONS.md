# EVIDENTIA SQL Operations and Database Objects

> **Status:** Planned PostgreSQL implementation guidance. The examples are design references, not proof that procedures, triggers, views or queries have been implemented or tested.

## 1. PostgreSQL implementation conventions

- Use PostgreSQL as the authoritative relational DBMS.
- Use SQLAlchemy for application database access and Alembic for schema migrations.
- Use bound parameters; never build SQL by concatenating user-supplied values.
- Use explicit transactions for related relational writes.
- Apply least-privilege database accounts and backend authorisation.
- Keep MinIO object operations outside the PostgreSQL transaction boundary and coordinate them through staged states and reconciliation.
- Use synthetic data only.

## 2. Relational schema creation order

A practical migration order that respects foreign-key dependencies is:

1. users
2. roles
3. permissions
4. user_roles
5. role_permissions
6. investigations
7. investigation_members
8. evidence_items
9. evidence_versions
10. reports
11. storage_objects
12. custody_events
13. verification_runs
14. processing_jobs
15. processing_inputs
16. processing_outputs
17. audit_events
18. audit_checkpoints
19. report_evidence

The reports table is created before storage_objects because storage_objects may reference report_id. The remaining foreign-key constraints can be added in the same migration after the referenced tables exist, or through a later Alembic revision.

## 3. SQL query requirements and examples

The $1 placeholder in the examples represents a bound parameter supplied by the PostgreSQL driver or prepared-statement interface. It is not user input to be concatenated into SQL text.

The following examples demonstrate the query styles required by the DBMS course. They should be adapted to the final DDL and validated against populated synthetic data.

### 3.1 Multi-table JOIN — investigation evidence inventory

~~~sql
SELECT
    i.case_reference,
    i.title AS investigation_title,
    e.evidence_reference,
    e.item_name,
    e.item_type,
    ev.version_number,
    ev.content_sha256,
    ev.file_size_bytes,
    so.bucket_name,
    so.object_key,
    so.storage_status
FROM investigations AS i
JOIN evidence_items AS e
    ON e.investigation_id = i.investigation_id
JOIN evidence_versions AS ev
    ON ev.evidence_id = e.evidence_id
LEFT JOIN storage_objects AS so
    ON so.evidence_version_id = ev.evidence_version_id
WHERE i.investigation_id = $1
ORDER BY e.evidence_reference, ev.version_number;
~~~

**Purpose:** Displays investigation evidence, versions, integrity hashes and storage references. The object key is metadata; the backend still checks authorisation before retrieving the object.

### 3.2 Nested query / NOT EXISTS — investigations without failed verification

~~~sql
SELECT
    i.investigation_id,
    i.case_reference,
    i.title
FROM investigations AS i
WHERE NOT EXISTS (
    SELECT 1
    FROM evidence_items AS e
    JOIN evidence_versions AS ev
        ON ev.evidence_id = e.evidence_id
    JOIN verification_runs AS vr
        ON vr.evidence_version_id = ev.evidence_version_id
    WHERE e.investigation_id = i.investigation_id
      AND vr.result = 'MISMATCH'
);
~~~

**Purpose:** Finds investigations that do not currently have a recorded mismatched verification run. This query is not a claim that every evidence item has been verified.

### 3.3 Set operation — users who are investigators or auditors

~~~sql
SELECT u.user_id, u.full_name, u.email
FROM users AS u
JOIN user_roles AS ur ON ur.user_id = u.user_id
JOIN roles AS r ON r.role_id = ur.role_id
WHERE r.role_code = 'INVESTIGATOR'

UNION

SELECT u.user_id, u.full_name, u.email
FROM users AS u
JOIN user_roles AS ur ON ur.user_id = u.user_id
JOIN roles AS r ON r.role_id = ur.role_id
WHERE r.role_code = 'AUDITOR';
~~~

**Purpose:** Demonstrates UNION and returns each matching user once. The query can be adjusted to INTERSECT or EXCEPT for additional course examples.

### 3.4 Aggregate query — evidence count by investigation

~~~sql
SELECT
    i.case_reference,
    i.title,
    COUNT(DISTINCT e.evidence_id) AS evidence_item_count,
    COUNT(DISTINCT ev.evidence_version_id) AS evidence_version_count
FROM investigations AS i
LEFT JOIN evidence_items AS e
    ON e.investigation_id = i.investigation_id
LEFT JOIN evidence_versions AS ev
    ON ev.evidence_id = e.evidence_id
GROUP BY i.investigation_id, i.case_reference, i.title
ORDER BY evidence_item_count DESC, i.case_reference;
~~~

**Purpose:** Demonstrates LEFT JOIN, COUNT, GROUP BY and ORDER BY while retaining investigations with no registered evidence.

### 3.5 Processing lineage query

~~~sql
WITH lineage_rows AS (
    SELECT
        pj.processing_job_id,
        pj.operation_name,
        'INPUT' AS direction,
        pi.input_order AS sequence_in_job,
        ei.evidence_id,
        ei.evidence_reference,
        ev.evidence_version_id,
        pi.input_sha256_snapshot AS content_sha256
    FROM processing_jobs AS pj
    JOIN processing_inputs AS pi
        ON pi.processing_job_id = pj.processing_job_id
    JOIN evidence_versions AS ev
        ON ev.evidence_version_id = pi.evidence_version_id
    JOIN evidence_items AS ei
        ON ei.evidence_id = ev.evidence_id
    WHERE pj.processing_job_id = $1

    UNION ALL

    SELECT
        pj.processing_job_id,
        pj.operation_name,
        'OUTPUT' AS direction,
        po.output_order AS sequence_in_job,
        ei.evidence_id,
        ei.evidence_reference,
        ev.evidence_version_id,
        po.output_sha256_snapshot AS content_sha256
    FROM processing_jobs AS pj
    JOIN processing_outputs AS po
        ON po.processing_job_id = pj.processing_job_id
    JOIN evidence_versions AS ev
        ON ev.evidence_version_id = po.evidence_version_id
    JOIN evidence_items AS ei
        ON ei.evidence_id = ev.evidence_id
    WHERE pj.processing_job_id = $1
)
SELECT *
FROM lineage_rows
ORDER BY
    CASE direction WHEN 'INPUT' THEN 1 ELSE 2 END,
    sequence_in_job;
~~~

**Purpose:** Shows which evidence versions a processing job consumed and which evidence items/versions it produced.

## 4. Planned views

| View | Purpose | Main source tables |
|---|---|---|
| v_investigation_evidence_summary | Investigation-level evidence counts and latest status | investigations, evidence_items, evidence_versions, verification_runs |
| v_evidence_inventory | Evidence references, item type, versions, hashes and storage status | evidence_items, evidence_versions, storage_objects |
| v_evidence_custody_history | Ordered custody history for each evidence item | custody_events, evidence_items, users |
| v_processing_lineage | Processing jobs with exact input and output versions | processing_jobs, processing_inputs, processing_outputs, evidence_versions, evidence_items |
| v_verification_history | Historical verification attempts and outcomes | verification_runs, evidence_versions, users |
| v_report_contents | Reports and the exact evidence versions included | reports, report_evidence, evidence_versions, evidence_items |

Views must apply only data the querying database role is allowed to see. Application-level authorisation must still be enforced before displaying investigation-specific records.

## 5. Planned stored procedures and functions

PostgreSQL supports both procedures (invoked with CALL) and functions (invoked in expressions or queries). The project should implement appropriate equivalents for the course's stored-procedure and function requirements.

| Proposed object | PostgreSQL object type | Responsibility |
|---|---|---|
| register_evidence_metadata | Procedure | Insert evidence item, first version and storage metadata after the object has been staged in MinIO |
| record_custody_event | Procedure | Validate and append a custody event with the relevant audit entry |
| complete_processing_job | Procedure | Record output mappings and final processing status within a relational transaction |
| fn_verify_evidence_hash | Function | Compare a calculated hash with the recorded baseline and return a verification result |
| fn_verify_audit_chain | Function | Recompute and compare a selected audit-event chain range |
| fn_user_has_permission | Function | Evaluate the user's global role-to-permission mapping; investigation membership must also be checked |

These objects should validate foreign-key ownership, use explicit transactions and return clear outcomes. They must also enforce cross-table scope rules: processing inputs/outputs must belong to the processing job's investigation, report evidence versions must belong to the report's investigation, and an audit event's evidence item must match its investigation when both are supplied. The application must not treat a procedure call as a substitute for checking user authorisation.

## 6. Planned triggers

| Trigger | Table | Event | Responsibility |
|---|---|---|---|
| trg_users_updated_at | users | BEFORE UPDATE | Maintain updated_at |
| trg_investigations_updated_at | investigations | BEFORE UPDATE | Maintain updated_at |
| trg_evidence_versions_immutable | evidence_versions | BEFORE UPDATE / DELETE | Prevent mutation or deletion of registered content hash, size and version identity |
| trg_append_audit_event | Relevant business tables or controlled write path | AFTER relevant changes | Append sanitised audit activity with actor context |
| trg_custody_event_audit | custody_events | AFTER INSERT | Create a corresponding audit entry or invoke the shared audit routine |

Avoid duplicating audit events if a business procedure already writes the corresponding audit row. Define one authoritative audit-write path and test it for duplicate logging and rollback behaviour.

Triggers do not make records tamper-proof. Database ownership, permissions, backups and external control of signing keys remain relevant.

## 7. Cross-table validation and transaction rules

Single-column foreign keys confirm that referenced rows exist; they do not always prove that the related rows belong to the same investigation. The trusted application service or a database procedure/trigger must validate these scope rules before commit:

- Each processing input and output evidence version belongs to the investigation referenced by its processing job.
- Each report_evidence version belongs to the investigation referenced by its report.
- If an audit event includes both investigation_id and evidence_id, the evidence item belongs to that investigation.
- The user initiating a protected operation has the required global permission and active membership in the target investigation.

These checks must run in the same relational transaction as the dependent insert/update wherever possible.

## 8. Cursor requirement — audit-chain verification

A cursor-based routine can demonstrate sequential audit verification for the course. A PL/pgSQL cursor can iterate audit events in sequence order and compare:

1. The first event's previous-event fields are empty.
2. Each later event references the expected preceding event.
3. Its previous_event_hash equals the prior event's event_hash.
4. The event hash recomputed from canonical event content matches the stored event_hash.
5. A checkpoint digest matches the selected chain state.
6. The ECDSA P-256 signature verifies against the trusted public key associated with signing_key_reference.

The routine should return the checked range, number of events examined, first mismatch sequence and outcome. It must not update historical event payloads or silently repair a mismatch.

A cursor is justified here because the chain is validated in order. Set-based SQL should remain the default for ordinary data retrieval.

## 9. Indexing strategy

The index list is a proposed baseline. The key/nonce uniqueness index is a security constraint, not merely a performance optimisation.

| Index | Table / columns | Reason |
|---|---|---|
| uq_users_email | users(email) UNIQUE | Login lookup and uniqueness |
| uq_case_reference | investigations(case_reference) UNIQUE | Case lookup |
| ix_investigations_status | investigations(status, priority) | Investigation work queues |
| uq_active_member | investigation_members(investigation_id, user_id) WHERE removed_at IS NULL | Prevent duplicate active membership |
| uq_evidence_reference | evidence_items(investigation_id, evidence_reference) UNIQUE | Case-scoped evidence lookup |
| ix_evidence_versions_item | evidence_versions(evidence_id, version_number) | Version history |
| uq_storage_location | storage_objects(storage_provider, bucket_name, object_key) UNIQUE | Object identity |
| uq_gcm_nonce_per_key | storage_objects(encryption_key_reference, encryption_nonce) UNIQUE | Prevent nonce reuse under the same key reference |
| ix_custody_evidence_time | custody_events(evidence_id, event_at) | Custody history |
| ix_verification_version_time | verification_runs(evidence_version_id, started_at) | Verification history |
| ix_processing_job_investigation | processing_jobs(investigation_id, started_at) | Investigation processing list |
| ix_processing_inputs_version | processing_inputs(evidence_version_id) | Find jobs using a version |
| ix_processing_outputs_version | processing_outputs(evidence_version_id) UNIQUE | Find the producing job |
| uq_audit_sequence | audit_events(sequence_number) UNIQUE | Ordered audit verification |
| ix_audit_investigation_sequence | audit_events(investigation_id, sequence_number) | Investigation-specific audit history |
| ix_reports_investigation_time | reports(investigation_id, requested_at) | Report history |
| ix_report_evidence_version | report_evidence(evidence_version_id) | Find reports referencing a version |

The encryption nonce uniqueness constraint is scoped to the key reference because AES-GCM requires a unique nonce for each encryption under the same key. The actual encryption key must not be stored in this table.

Do not create every possible index automatically. Check the query plan and write overhead after implementation.

## 9.1 Duplicate-content detection

The original intake hash is not globally UNIQUE in evidence_versions. Identical bytes may be submitted more than once legitimately, and the project requirement is to detect and record an exact-content duplicate attempt without silently deleting or overwriting an existing evidence item.

During intake, the backend should:

1. Calculate SHA-256 over the submitted original bytes.
2. Search the permitted scope (for example, the same investigation or an authorised cross-investigation scope) for an existing content_sha256.
3. Continue only according to the documented duplicate-handling policy; do not overwrite the existing item.
4. Record the duplicate attempt and the matched evidence reference in a sanitised audit event, using a stable action code such as EVIDENCE_DUPLICATE_UPLOAD_DETECTED.
5. Preserve the new upload attempt's outcome for review, even when a new evidence item is not created.

No content hash uniqueness constraint should be added unless the project later adopts a policy that explicitly prohibits duplicate evidence records. Duplicate detection is a business rule and must respect investigation access permissions.

## 10. Transaction and object-storage coordination

PostgreSQL and MinIO do not share one ACID transaction. The implementation must coordinate them with explicit state transitions.

Recommended pattern:

1. Validate request, user permissions and file metadata.
2. Calculate SHA-256 over original input bytes.
3. Compress only if beneficial.
4. Encrypt the stored representation using AES-256-GCM with a unique nonce.
5. Upload to a unique, private MinIO key.
6. In one PostgreSQL transaction, insert evidence metadata, version, storage reference and audit event.
7. Mark the storage object AVAILABLE only when the relational registration is committed and the object has been confirmed.
8. Reconcile failed relational commits, interrupted uploads and ORPHANED objects through a controlled recovery process.

The system must never report a successful evidence registration while the object is missing or unavailable.

## 11. Data population plan

Use synthetic data that exercises all relationships:

- Users with different roles and permissions.
- Investigations with different statuses and priorities.
- Active and removed investigation memberships.
- Original, working-copy and derived evidence items.
- Multiple versions for at least one logical evidence item.
- Multiple storage metadata rows where replicas are demonstrated.
- Collection, access, transfer, examination and export custody events.
- MATCH, MISMATCH and ERROR verification examples.
- Processing jobs with multiple inputs and outputs.
- Linked audit events and signed-checkpoint test fixtures.
- Reports containing exact evidence versions.

Insert records in foreign-key dependency order. For each dataset, include a short description, expected result and reset method. Never use real case evidence, personal data, credentials or private keys.

## 12. Testing and validation

| Test area | Example validation |
|---|---|
| Primary/foreign keys | Reject duplicate identifiers and orphan references |
| Unique constraints | Reject duplicate email, case reference and evidence reference within an investigation |
| Check constraints | Reject invalid statuses, negative file sizes and malformed hash strings |
| RBAC | Confirm that a role without the required permission cannot perform the operation |
| Investigation membership | Reject a duplicate active membership but permit a later re-join after removal |
| Evidence versioning | Reject changes to a registered content hash or version identity |
| Storage metadata | Reject rows with both or neither owner foreign key populated |
| AES-GCM metadata | Reject a nonce with an invalid length and duplicate key/nonce pair |
| Custody | Reject transfer events without both custodians |
| Processing lineage | Reject duplicate input/output order and duplicate output-version attribution |
| Audit chain | Detect a changed event hash, broken predecessor link or invalid checkpoint signature |
| Reports | Confirm that the report contains the exact evidence versions recorded in report_evidence |
| Query correctness | Compare query results with known synthetic fixtures |
| Performance | Review EXPLAIN ANALYZE for high-use queries after realistic data population |

Record test ID, preconditions, input data, SQL/API operation, expected result, actual result, pass/fail status and defect reference. Do not claim a test has passed until it has been executed.
