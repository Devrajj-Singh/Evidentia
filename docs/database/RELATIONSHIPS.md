# EVIDENTIA Table Relationships

> **Status:** Proposed logical relationships. Validate against the final ERD and migration scripts before implementation.

## 1. Relationship conventions

- **1:1** — one row on each side, enforced by a unique foreign key where required.
- **1:M** — one parent can be related to many child rows; the child contains the foreign key.
- **M:N** — many-to-many relationship resolved through a junction table.
- Optional foreign keys are shown as optional relationships.
- All relationship names describe data ownership or participation, not a claim that the application feature is already implemented.

## 2. Relationship matrix

| Parent | Child | Cardinality | Foreign key / key mapping | Explanation |
|---|---|---|---|---|
| users | user_roles | 1:M | user_roles.user_id | A user can hold multiple roles |
| roles | user_roles | 1:M | user_roles.role_id | A role can be assigned to multiple users |
| roles | role_permissions | 1:M | role_permissions.role_id | A role can include multiple permissions |
| permissions | role_permissions | 1:M | role_permissions.permission_id | A permission can be granted to multiple roles |
| users | investigations | 1:M | investigations.created_by_user_id | A user can create multiple investigations |
| investigations | investigation_members | 1:M | investigation_members.investigation_id | An investigation has member assignments |
| users | investigation_members | 1:M | investigation_members.user_id | A user can join multiple investigations |
| users | investigation_members | 1:M | investigation_members.assigned_by_user_id | A user can assign members to investigations |
| investigations | evidence_items | 1:M | evidence_items.investigation_id | An investigation contains evidence items |
| users | evidence_items | 1:M | evidence_items.registered_by_user_id | A user can register multiple evidence items |
| users | evidence_items | 1:M, optional | evidence_items.collected_by_user_id | A user may be recorded as collector |
| evidence_items | evidence_versions | 1:M | evidence_versions.evidence_id | Each item can have multiple immutable versions |
| evidence_versions | storage_objects | 1:M, optional | storage_objects.evidence_version_id | A version can have one or more storage representations |
| reports | storage_objects | 1:M, optional | storage_objects.report_id | A report can have one or more stored exports |
| evidence_items | custody_events | 1:M | custody_events.evidence_id | Each evidence item can have many custody events |
| evidence_versions | custody_events | 1:M, optional | custody_events.evidence_version_id + evidence_id | A custody event can refer to a specific version |
| users | custody_events | 1:M | custody_events.actor_user_id | A user can perform many custody actions |
| users | custody_events | 1:M, optional | from_user_id / to_user_id | A user can be a prior or new custodian |
| evidence_versions | verification_runs | 1:M | verification_runs.evidence_version_id | A version can be verified repeatedly |
| users | verification_runs | 1:M | verification_runs.requested_by_user_id | A user can request multiple verification runs |
| investigations | processing_jobs | 1:M | processing_jobs.investigation_id | An investigation can contain multiple processing jobs |
| users | processing_jobs | 1:M | processing_jobs.initiated_by_user_id | A user can initiate multiple processing jobs |
| processing_jobs | processing_inputs | 1:M | processing_inputs.processing_job_id | A job can consume multiple input versions |
| evidence_versions | processing_inputs | 1:M | processing_inputs.evidence_version_id | A version can be used by multiple jobs |
| processing_jobs | processing_outputs | 1:M | processing_outputs.processing_job_id | A job can produce multiple output versions |
| evidence_versions | processing_outputs | 1:0..1 | processing_outputs.evidence_version_id (UQ) | A version is attributed to at most one producing job |
| users | audit_events | 1:M, optional | audit_events.actor_user_id | A user can generate many audit events; system events can have no user actor |
| investigations | audit_events | 1:M, optional | audit_events.investigation_id | An event can be associated with an investigation |
| evidence_items | audit_events | 1:M, optional | audit_events.evidence_id | An event can be associated with an evidence item |
| audit_events | audit_events | self-reference | previous_event_id | Each audit event may identify its predecessor |
| audit_events | audit_checkpoints | 1:0..1 | audit_checkpoints.through_event_id (UQ) | A checkpoint covers a selected terminal event |
| investigations | reports | 1:M | reports.investigation_id | An investigation can have multiple reports |
| users | reports | 1:M | reports.generated_by_user_id | A user can generate/request multiple reports |
| reports | report_evidence | 1:M | report_evidence.report_id | A report can include multiple evidence versions |
| evidence_versions | report_evidence | 1:M | report_evidence.evidence_version_id | A version can appear in multiple reports |

## 3. Many-to-many relationships

### 3.1 Users and roles

Directly storing role names in users would create repeating groups and make role changes difficult to constrain. The user_roles junction table resolves this relationship.

- One user can have many user_roles records.
- One role can have many user_roles records.
- The composite primary key (user_id, role_id) prevents duplicate assignments.

### 3.2 Roles and permissions

The role_permissions junction table resolves the many-to-many mapping.

- One role can have many permissions.
- One permission can be granted to many roles.
- The composite primary key (role_id, permission_id) prevents duplicate grants.

### 3.3 Processing jobs and evidence versions

The processing_inputs and processing_outputs tables separately model the job's input and output sides. This avoids a single parent-evidence field that would fail to represent jobs consuming or producing multiple artefacts.

A processing job can consume several evidence versions and create several new evidence versions. A derived evidence item is registered separately and then mapped as an output of the job.

### 3.4 Reports and evidence versions

The report_evidence junction table records the exact versions included in a report, with an inclusion reason and display order. A report must not rely only on an evidence item identifier because the included version matters for reproducibility.

## 4. Important optional relationships and integrity rules

### 4.1 Evidence storage ownership

storage_objects supports two mutually exclusive owners:

- evidence_version_id is populated and report_id is NULL for evidence storage.
- report_id is populated and evidence_version_id is NULL for a stored report export.

A CHECK constraint must enforce that exactly one owner is populated. This keeps object-location metadata in one consistent table without allowing an object row to represent two unrelated owners.

### 4.2 Version-specific custody event

custody_events always belongs to one evidence item. It may optionally reference a specific version. When a version is supplied, a composite foreign key on (evidence_version_id, evidence_id) ensures that the version belongs to the same evidence item.

### 4.3 Active investigation membership

investigation_members retains a membership row after removal by setting removed_at. A partial unique index permits only one active row for a given investigation/user pair while allowing historical memberships to remain.

### 4.4 Audit-chain relation

Each audit event after the first identifies a previous event. A controlled append operation must serialise writes so concurrent events do not create conflicting chain successors. A unique constraint/index on non-NULL previous_event_id can enforce at most one successor per event for a single linear chain. Event hashes and signed checkpoints support verification; they do not make the underlying database immutable.

### 4.5 Application role versus investigation membership

user_roles answers: “Which global roles does this account hold?”  
investigation_members answers: “Which investigation is this account assigned to, and in what capacity?”

Both checks are required for protected investigation operations. Global role membership alone should not grant access to every investigation.

## 5. Lifecycle relationship flow

~~~mermaid
flowchart TD
    U["Users / Roles / Permissions"] --> IM["Investigation Members"]
    U --> I["Investigations"]
    I --> EI["Evidence Items"]
    EI --> EV["Evidence Versions"]
    EV --> SO["MinIO Storage Objects"]
    EI --> CE["Custody Events"]
    EV --> VR["Verification Runs"]
    I --> PJ["Processing Jobs"]
    PJ --> PI["Processing Inputs"]
    EV --> PI
    PJ --> PO["Processing Outputs"]
    PO --> EV2["Produced Evidence Versions"]
    U --> AE["Audit Events"]
    I --> AE
    EI --> AE
    AE --> AC["Signed Audit Checkpoints"]
    I --> R["Reports"]
    R --> RE["Report Evidence"]
    EV --> RE
    R --> RS["Report Export Objects"]
~~~

The diagram is a simplified process view. The full logical ERD includes all foreign keys and cardinalities.

## 6. Referential actions

Use conservative referential actions for forensic and audit records:

- Prefer RESTRICT / NO ACTION for deletion of users, investigations, evidence items, versions, custody events, audit events, checkpoints and reports that have dependent records.
- Do not use cascading deletes for evidence, custody history, processing lineage or audit history.
- A deactivated user remains referenced by historical rows.
- Removal from an investigation is represented by removed_at, not deletion.
- Role-permission or user-role mapping removal is audited before the mapping is deleted.
- Corrections to custody/audit records are appended as new explanatory events rather than silently replacing historical facts.

## 7. Relationship validation checklist

Before physical implementation, verify:

- Every foreign key points to a defined primary or unique key.
- Many-to-many relationships have junction tables.
- Every junction table has a composite primary key or equivalent uniqueness rule.
- Optionality is explicit.
- Evidence version references belong to the correct evidence item.
- Processing outputs identify produced evidence versions.
- Reports reference exact evidence versions.
- Storage object ownership is mutually exclusive.
- Deletion rules preserve the historical evidence lifecycle.
