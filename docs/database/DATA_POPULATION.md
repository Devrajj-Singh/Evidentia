# EVIDENTIA Data Population Plan

> **Status:** Planned synthetic test-data design. No live or real case evidence is included.

## 1. Purpose

This document defines how the EVIDENTIA database will be populated for development, demonstration and DBMS evaluation. Test data must cover all 19 proposed tables and exercise both normal and negative cases.

## 2. Data safety rules

- Use project-generated synthetic names, emails, investigations and evidence metadata.
- Generate synthetic TXT, CSV and JSON files for evidence-processing demonstrations.
- Public NIST CFReDS files may be used only after checking the usage conditions of the selected sample.
- Do not commit private victim data, company data, law-enforcement case data, real credentials, encryption keys or unredacted logs.
- Never place binary evidence content in the PostgreSQL seed script; upload the object to a local/private MinIO bucket and seed only its metadata/reference.
- Use non-production test keys and clearly mark them as demonstration-only.

## 3. Recommended population coverage

| Table | Minimum demonstration coverage |
|---|---|
| users | Administrator, investigator, auditor and inactive account |
| roles | ADMIN, INVESTIGATOR, AUDITOR |
| permissions | Create/view evidence, view custody, verify evidence, generate report |
| user_roles | Single-role and multi-role user assignments |
| role_permissions | Permissions granted to multiple roles |
| investigations | OPEN, IN_PROGRESS, ON_HOLD and CLOSED examples |
| investigation_members | Lead, investigator, reviewer, observer; active and removed memberships |
| evidence_items | ORIGINAL, WORKING_COPY and DERIVED artefacts |
| evidence_versions | Multiple versions for at least one logical evidence item |
| storage_objects | Evidence object, report export, PENDING/AVAILABLE/FAILED test states; unique key/nonce coverage |
| custody_events | COLLECTED, REGISTERED, ACCESSED, TRANSFERRED, EXAMINED and EXPORTED |
| verification_runs | MATCH, MISMATCH and ERROR outcomes |
| processing_jobs | Completed, failed and cancelled job examples |
| processing_inputs | A job with one input and another with multiple inputs |
| processing_outputs | A job with one output and another with multiple outputs |
| audit_events | Sequential linked events, one system event and one investigation/evidence event |
| audit_checkpoints | A signed test checkpoint and verification outcomes |
| reports | Evidence inventory, custody history, lineage and verification summary |
| report_evidence | Reports containing multiple exact evidence versions |

## 4. Insertion dependency order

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

The physical migration order may create some tables first and add foreign-key constraints in later revisions. The population order must still respect referential integrity.

## 5. Core synthetic scenarios

### Scenario A — Standard evidence intake

- Create an investigator and an investigation.
- Register one ORIGINAL evidence item.
- Add its first evidence version with a generated SHA-256 hash and file size.
- Upload a test object to MinIO.
- Add a storage_objects row with compression/encryption metadata.
- Record the evidence registration and collection custody events.
- Verify that evidence metadata, version and storage reference are linked correctly.

### Scenario B — Duplicate-content attempt

- Create a second synthetic upload with the same byte content as an existing sample.
- Recompute the SHA-256 hash.
- Demonstrate duplicate detection without deleting or overwriting the original item.
- Record the upload attempt/result through the application audit process.

### Scenario C — Working copy and derived output

- Create a processing job with multiple input evidence versions.
- Register a new WORKING_COPY or DERIVED evidence item and its version.
- Insert processing_inputs and processing_outputs rows in the same logical workflow.
- Confirm that the lineage query can trace each output to all source inputs.
- Preserve the original item and version.

### Scenario D — Verification outcomes

- Run a matching verification against the registered baseline.
- Run a deliberate negative test using altered synthetic bytes.
- Record MISMATCH or ERROR without altering the stored baseline.
- Confirm that the result history remains available.

### Scenario E — Custody transfer

- Record a transfer with both from_user_id and to_user_id.
- Verify that a transfer lacking either custodian is rejected.
- Retain the custody event after the investigation is closed.

### Scenario F — Audit checkpoint

- Append sequential audit events through the controlled write path.
- Calculate an audit digest through a selected terminal event.
- Sign the digest with a non-production ECDSA P-256 test key.
- Verify the signature with the matching test public key.
- Alter a test copy of an event to confirm that chain verification detects the mismatch.

### Scenario G — Report generation

- Generate an evidence inventory or custody report for one investigation.
- Insert report_evidence rows for exact evidence versions.
- Export a synthetic report file to MinIO.
- Store the report object reference in storage_objects with report_id populated.
- Verify that the report references the expected evidence versions.

## 6. Expected validation checks

- Every foreign key resolves to an existing parent.
- Duplicate account email and case reference are rejected.
- Evidence references are unique within an investigation.
- Duplicate active investigation membership is rejected; a removed member can be assigned again.
- Invalid status values, negative file sizes and malformed hashes are rejected.
- Storage object rows cannot reference both an evidence version and a report, or neither.
- A repeated AES-GCM nonce under the same key reference is rejected.
- A transfer event requires both custodians.
- Processing input/output order is unique within a job.
- A produced evidence version cannot be attributed to multiple processing jobs.
- Verification results do not update the baseline content hash.
- Audit-chain and checkpoint verification detect modified or broken test records.
- Report evidence mappings point to exact versions in the report's investigation.

## 7. Seed-data deliverables

The implementation stage should add version-controlled synthetic SQL seed scripts or Python seed utilities under a database seed directory. Include:

- A deterministic seed/reset strategy.
- A clear dataset description.
- Expected result counts for key queries.
- Negative test fixtures.
- MinIO bucket/object setup instructions.
- A note identifying all test keys and synthetic files.

Do not describe a dataset as populated until the seed scripts have been executed and the resulting records have been inspected.
