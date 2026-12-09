# Contributing to EVIDENTIA

Thank you for contributing. This repository is maintained by a three-person academic project team.

## Team responsibilities

- **Project Coordinator & Integration Lead:** architecture, repository administration, overall project security, integration, testing coordination and documentation.
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS and browser-level integration.
- **Backend & Database:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic and evidence-storage workflows.

All contributors should understand the overall architecture and coordinate changes across module boundaries.

## Branch strategy

- `main`: stable, reviewed project state.
- `develop`: integration branch for completed features.
- `feature/frontend-<name>`: frontend work.
- `feature/backend-<name>`: backend work.
- `feature/database-<name>`: schema and database work.
- `fix/<name>`: bug fixes.
- `docs/<name>`: documentation changes.

## Workflow

1. Pull the latest `develop` branch.
2. Create a focused branch for the task.
3. Make small, logically grouped commits.
4. Run relevant tests and checks.
5. Open a pull request into `develop`.
6. Request review from the relevant teammate.
7. Merge only after review and resolving conflicts.

Promote tested releases from `develop` to `main`.

## Commit message convention

- `feat:` new functionality
- `fix:` bug fix
- `docs:` documentation
- `test:` tests
- `refactor:` code restructuring
- `chore:` tooling or maintenance
- `security:` security-related change

Examples:
- `feat: add evidence registration endpoint`
- `docs: document evidence storage workflow`
- `test: add SHA-256 verification tests`

## Pull request checklist

- [ ] The change has a clear purpose and scope.
- [ ] Relevant tests and checks have been run.
- [ ] No credentials, private keys, real evidence or personal data are included.
- [ ] Database migrations are included when schema changes are made.
- [ ] API or schema changes are documented.
- [ ] Original evidence is not overwritten by processing.
- [ ] Access-control checks are enforced for protected records and files.

## Cross-component coordination

Agree on API contracts, database schema, identifiers, error responses and file-storage references before implementing dependent frontend and backend features.
