<!-- Normal PRs target develop. Release PRs from develop to main are coordinated by the Project Coordinator. Use a draft PR while work is incomplete. Never include real evidence, personal data, credentials or private keys. -->
## Summary
What problem does this change solve, and what changed?

## Related issue
Closes #

## Change type
- [ ] feat — new functionality
- [ ] fix — bug fix
- [ ] security — security improvement
- [ ] refactor — internal restructuring
- [ ] test — tests
- [ ] docs — documentation
- [ ] chore / build / ci — tooling or maintenance

## Area / module
- [ ] Frontend
- [ ] Backend / API
- [ ] Database / migrations
- [ ] M1 - User & Investigation Management
- [ ] M2 - Evidence Registry & Intake
- [ ] M3 - Secure Evidence Preservation
- [ ] M4 - Custody & Audit Management
- [ ] M5 - Processing Provenance & Lineage
- [ ] M6 - Verification & Evidence Reporting
- [ ] M7 - Optional AI Retrieval
- [ ] Storage / Infrastructure
- [ ] Documentation

## What changed
- 
- 

## Design / implementation notes
Mention relevant architecture decisions, API changes, database relationships, storage references or security considerations.

## How tested
List exact commands and honest results. Do not write only "tested".

| Check | Command / procedure | Result |
|---|---|---|
| Backend |  | Not run / Pass / Fail |
| Frontend |  | Not run / Pass / Fail |
| Database / migrations |  | Not run / Pass / Fail |
| Security / evidence workflow |  | Not run / Pass / Fail |
| Manual verification |  | Not run / Pass / Fail |

## Database and API impact
- [ ] No schema change
- [ ] Migration included and reviewed
- [ ] Existing data compatibility considered
- [ ] API contract updated / documented
- [ ] Frontend and backend contract coordinated
- [ ] Not applicable

Explain relevant changes:

## Security and evidence integrity
- [ ] No secrets, private keys, real evidence or personal data are included.
- [ ] Server-side authorisation is enforced for protected operations.
- [ ] Original evidence bytes are not overwritten.
- [ ] Hashing, encryption, compression and key handling are correct where relevant.
- [ ] Audit events, failure cases and storage restrictions are considered.
- [ ] Not applicable (explain why).

## Screenshots / behaviour evidence
Add screenshots or sanitised output for UI/workflow changes. Never attach real evidence or sensitive records.

## Known limitations / follow-ups
List intentionally deferred work or link follow-up issues.

## Author checklist
- [ ] Branch is based on latest develop.
- [ ] PR targets develop (unless this is an authorised release PR).
- [ ] Change is focused and contains no unrelated work.
- [ ] Relevant tests/checks have been run; unrun checks are marked honestly.
- [ ] Documentation is updated where needed.
- [ ] I reviewed my diff and removed debug code.
- [ ] No secrets, private keys, real evidence or personal data are committed.
- [ ] Related issue is linked.
- [ ] Another teammate can review this PR.
