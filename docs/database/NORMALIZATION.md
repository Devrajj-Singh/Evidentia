# EVIDENTIA Normalisation Analysis

> **Status:** Proposed logical analysis. Confirm each dependency against the final physical DDL and sample data before submission.

## 1. Purpose

Normalisation organises relational data to reduce redundancy and prevent insertion, update and deletion anomalies. EVIDENTIA's logical model is designed toward BCNF where applicable, while preserving the relationships required for evidence lifecycle traceability.

The analysis covers the 19 proposed relations. It distinguishes primary keys, candidate keys, functional dependencies and junction-table relationships.

## 2. Functional dependency notation

A functional dependency X → Y means that for any valid relation state, a value of X determines exactly one value of Y.

- A **superkey** determines all attributes in a relation.
- A **candidate key** is a minimal superkey.
- A **prime attribute** is part of at least one candidate key.
- A relation is in **BCNF** when every non-trivial functional dependency has a superkey as its determinant.

The candidate keys below depend on the stated UNIQUE constraints being implemented.

## 3. Functional dependencies by relation

| Relation | Candidate key(s) | Principal functional dependency |
|---|---|---|
| users | user_id; email | user_id → full_name, email, password_hash, account state and timestamps; email → user attributes |
| roles | role_id; role_code; role_name | role_id → role_code, role_name, description, created_at |
| permissions | permission_id; permission_code; (resource, action) | permission_id → permission_code, resource, action, description |
| user_roles | (user_id, role_id) | (user_id, role_id) → assigned_by_user_id, assigned_at |
| role_permissions | (role_id, permission_id) | (role_id, permission_id) determines the mapping row |
| investigations | investigation_id; case_reference | investigation_id → case_reference, title, description, status, priority and creator/timestamps |
| investigation_members | investigation_member_id | investigation_member_id → investigation_id, user_id, membership_type and membership timestamps |
| evidence_items | evidence_id; (investigation_id, evidence_reference) | evidence_id → investigation, reference, item metadata and registration details |
| evidence_versions | evidence_version_id; (evidence_id, version_number) | evidence_version_id → evidence_id, version number, content hash, size and version metadata |
| storage_objects | storage_object_id; (storage_provider, bucket_name, object_key) | storage_object_id → owner reference, location and storage metadata |
| custody_events | custody_event_id | custody_event_id → evidence, optional version, event type, actor and event details |
| verification_runs | verification_run_id | verification_run_id → evidence version, requester, hashes, result and timestamps |
| processing_jobs | processing_job_id | processing_job_id → investigation, operator, tool, configuration, status and execution details |
| processing_inputs | (processing_job_id, input_order); (processing_job_id, evidence_version_id) when uniqueness is enforced | (processing_job_id, input_order) → evidence_version_id, input hash snapshot |
| processing_outputs | (processing_job_id, output_order); evidence_version_id when unique | (processing_job_id, output_order) → evidence_version_id, output hash snapshot |
| audit_events | audit_event_id; sequence_number; event_hash | Each candidate key determines actor, optional target references, action, timestamp and hash-link metadata |
| audit_checkpoints | audit_checkpoint_id; checkpoint_number; through_event_id | Each candidate key determines checkpoint digest, signature, key reference and verification status |
| reports | report_id | report_id → investigation, generator, report type, parameters, status and output metadata |
| report_evidence | (report_id, evidence_version_id); (report_id, display_order) when unique | (report_id, evidence_version_id) → display_order, inclusion_reason |

### Notes on selected dependencies

**users:** email is unique and normalised before insertion. If the system permits email changes, email remains a candidate key only for the current row state.

**evidence_items:** evidence_reference is unique only within its investigation. It is not globally unique by itself.

**evidence_versions:** version_number is unique within one evidence item, so the composite candidate key is (evidence_id, version_number).

**processing_inputs:** input_order is unique within a job. The evidence version is also unique per job if the additional UNIQUE constraint is applied.

**processing_outputs:** each evidence version is attributed to at most one producing job in this model. The unique evidence_version_id therefore provides an alternate candidate key.

**audit_events:** event_hash and sequence_number are unique identifiers for event content/order in the proposed schema. The previous-event pointer enforces chain succession, not a separate descriptive dependency.

## 4. First Normal Form (1NF)

A relation satisfies 1NF when each column stores a single value from its defined domain and repeating groups are not stored in a single field.

EVIDENTIA's design supports 1NF by:

- Storing each user account as one row in users.
- Storing each assigned role as a separate row in user_roles rather than a comma-separated role list.
- Storing each granted permission as a separate row in role_permissions.
- Storing each investigation member as a separate row in investigation_members.
- Storing each evidence version as its own row in evidence_versions.
- Storing each processing input and output as separate rows in processing_inputs and processing_outputs.
- Storing each report/evidence-version association as a separate row in report_evidence.

**Example of a non-1NF design to avoid:**

| user_id | roles |
|---|---|
| U001 | ADMIN, INVESTIGATOR |

The roles column contains multiple values. The correct representation is one users row and separate user_roles rows.

### JSONB boundary

configuration_snapshot, event_payload and parameters_snapshot are retained as opaque, versioned snapshots for processing configuration, audit context and report filters. They must not be used to hide relational attributes that require joins, foreign keys, uniqueness, filtering or independent lifecycle management. Any such attribute should be promoted into a normalised column or child relation. Under that boundary, the relational attributes are atomic for the logical model.

## 5. Second Normal Form (2NF)

A relation satisfies 2NF when it is in 1NF and every non-prime attribute depends on the whole candidate key, not merely a proper subset of a composite candidate key.

The design addresses 2NF as follows:

- user_roles uses the composite key (user_id, role_id). Assignment metadata belongs to that complete assignment, not to only the user or only the role.
- role_permissions contains only the complete role/permission association and has no descriptive role or permission attributes duplicated in it.
- processing_inputs uses (processing_job_id, input_order). The chosen input version and its hash snapshot belong to that specific input position within the job.
- processing_outputs uses (processing_job_id, output_order). The produced version and its output hash belong to that output position.
- report_evidence uses (report_id, evidence_version_id). Display order and inclusion reason belong to the specific inclusion of that version in that report.

For relations with a single-column primary key, partial dependency on a proper subset of that primary key cannot occur.

## 6. Third Normal Form (3NF)

A relation satisfies 3NF when it is in 2NF and non-key attributes do not depend transitively on a candidate key through another non-key attribute.

The design avoids common transitive dependencies:

- Role names and descriptions are stored in roles, not repeated in users or user_roles.
- Permission descriptions and resource/action definitions are stored in permissions, not repeated in role_permissions.
- User names and email addresses are stored in users, not duplicated in investigation membership, custody or report rows.
- Investigation titles and status are stored in investigations, not repeated in evidence_items, processing_jobs or reports.
- Evidence item metadata is stored in evidence_items; version-specific hashes, size and media type are stored in evidence_versions.
- Storage location and encryption/compression metadata are stored in storage_objects, not copied into every evidence lifecycle record.
- Tool name/version/configuration is stored in processing_jobs; the input/output mapping tables store references to exact evidence versions.
- Report metadata is stored in reports; evidence inclusion relationships are in report_evidence.

This separation prevents updating a user's name, role description, investigation title or evidence storage reference in many unrelated rows.

## 7. Boyce-Codd Normal Form (BCNF)

A relation is in BCNF when every determinant of a non-trivial functional dependency is a candidate key.

Under the proposed candidate keys and uniqueness constraints, the scalar relational attributes in the 19 core relations are designed to satisfy BCNF:

- Master relations (users, roles, permissions) use their identifiers and declared unique business keys.
- Transaction/event relations use unique identifiers and do not store descriptive attributes from parent entities.
- Junction relations use complete composite keys.
- Processing input/output relations use ordered composite keys and declared alternate unique keys.
- Report inclusion uses a composite key for each report/version pair.

This conclusion is conditional on implementing the declared UNIQUE constraints. A future change that introduces a dependency such as tool_name → tool_vendor or permission_code → resource/action must be evaluated; if the determinant is not a candidate key, a separate relation or revised candidate-key constraint may be necessary.

## 8. Anomaly prevention examples

| Anomaly | Poor design example | EVIDENTIA design response |
|---|---|---|
| Insertion | Cannot create a role until at least one user exists because role data is stored in the user row | roles is independent of users |
| Update | Changing a role description requires editing many user rows | Description stored once in roles |
| Deletion | Removing a user accidentally deletes the only record of a role or permission | Separate master and junction tables; restrictive deletion and audit |
| Repeating group | Multiple evidence files stored in one investigation column | Separate evidence_items rows |
| Version ambiguity | Replacing a file overwrites the only stored hash | Immutable evidence_versions rows |
| Lineage loss | One parent_evidence_id cannot represent a job with several inputs | processing_inputs and processing_outputs |
| Report drift | Report references only an evidence item and not the version used | report_evidence links exact evidence_version_id |

## 9. Normalisation caveats and denormalisation policy

Normalisation does not prohibit useful indexes or carefully designed read models. EVIDENTIA should not duplicate user names, role descriptions, investigation titles or evidence metadata merely to simplify display queries.

A report may store a generated content hash and a sanitised parameter snapshot because these values document the generated artefact at a point in time. They are not substitutes for the source records.

If a future performance requirement justifies a materialised view or cached summary, document it as a deliberate derived read model and provide a refresh/reconciliation strategy. Do not silently duplicate source-of-truth values.

## 10. Conclusion

The proposed logical schema separates independent subjects, uses junction tables for many-to-many relationships and preserves evidence versions and processing lineage. Under the stated functional dependencies and declared candidate-key constraints, the design is intended to satisfy 1NF, 2NF, 3NF and BCNF where applicable.

The final academic normalisation submission should show at least one worked decomposition example using the actual project attributes and demonstrate that decomposed relations preserve the required dependencies and allow lossless reconstruction.
