# Contributing to EVIDENTIA

EVIDENTIA is maintained by a three-person academic project team. These conventions keep work coordinated and protect stable branches.

## Team responsibilities
- **Devraj — Project Coordinator & Integration Lead:** architecture, repository administration, overall project security, integration, testing coordination and documentation.
- **Fairy — Frontend:** Next.js, React, TypeScript, Tailwind CSS and browser-level integration.
- **Devansh — Backend & Database:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic and evidence-storage workflows.

Everyone should understand the overall architecture and coordinate changes across module boundaries.

## Branch model
- `main`: stable, reviewed project state. Do not develop features directly here.
- `develop`: shared integration branch. Feature branches merge here through pull requests.
- `feature/<area>-<short-name>`: new functionality.
- `fix/<area>-<short-name>`: bug fixes.
- `security/<short-name>`: security improvements.
- `test/<area>-<short-name>`: test-only changes.
- `docs/<short-name>`: documentation.
- `chore/<short-name>`: tooling and maintenance.

Examples: `feature/frontend-investigation-dashboard`, `feature/backend-evidence-intake`, `feature/database-evidence-schema`, `fix/storage-object-reference`, `security/audit-checkpoint-signing`.

Use lowercase kebab-case. Keep each branch focused on one issue or cohesive feature.

## Standard contributor workflow

Start from the latest integration branch:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/backend-evidence-intake
```

After making changes:

```bash
git status
git add <specific-files>
git commit -m "feat(evidence): add evidence intake endpoint"
git push -u origin feature/backend-evidence-intake
```

On GitHub, open **Pull requests → New pull request**:
- **Base:** `develop`
- **Compare:** your feature branch
- Use the pull request template.
- Link the tracking issue with `Closes #123`.
- Request review from a teammate.

Do not push directly to `main` or `develop`. If branch protection is not yet activated in GitHub Settings, follow this rule voluntarily until enforced.

## Pull request rules
1. One PR represents one issue or cohesive change.
2. PRs normally target `develop`, never `main`.
3. Use a draft PR while implementation or testing is incomplete.
4. Keep PRs focused and reasonably small.
5. Explain what changed, why, and how it was tested.
6. Include exact test commands and honest results.
7. Update migrations, API contracts and documentation when affected.
8. Resolve review conversations before merging.
9. Do not approve your own PR. At least one other teammate should review it.
10. Prefer squash merging and delete the feature branch after merging.
11. Release PRs from `develop` to `main` are coordinated by the Project Coordinator after integration and verification.

## Commit message convention
Use:

```text
<type>(<scope>): <short imperative summary>
```

Examples: `feat(evidence): add evidence intake endpoint`, `fix(storage): reject invalid object references`, `security(audit): sign audit checkpoints`, `test(integrity): verify hash after retrieval`, `docs(workflow): explain pull request process`.

See [Commit Message Convention](docs/COMMIT_CONVENTION.md) for types, scopes and writing rules.

## Review responsibilities
Reviewers check correctness, scope, readability, tests, documentation, database constraints and migration safety, API compatibility, server-side authorisation, sensitive-data handling, evidence preservation and relevant security controls.

## Database and API coordination
Before dependent frontend/backend work begins, agree on API routes, request/response schemas, error formats, database entities and identifiers, object-storage references, authorisation rules and audit events.

Database schema changes must include an Alembic migration. Do not edit an already-applied migration; create a new migration instead.

## Security and evidence handling
- Never commit real `.env` files, passwords, tokens, private keys or encryption keys.
- Never commit real case evidence, personal information or confidential records.
- Use synthetic test files and sanitised logs.
- Keep original evidence unchanged; process distinct working copies.
- Do not claim integrity, immutability or legal admissibility beyond what has been implemented and tested.
- Report vulnerabilities privately using the repository Security Policy.

## More guidance
- [Development and PR workflow](docs/DEVELOPMENT_WORKFLOW.md)
- [Commit message convention](docs/COMMIT_CONVENTION.md)
- [Branch protection policy](docs/BRANCH_PROTECTION.md)
- [Security policy](SECURITY.md)
