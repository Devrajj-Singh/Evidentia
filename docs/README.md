# EVIDENTIA Documentation

This directory contains the project design, architecture and workflow documentation. Documentation describes the intended system unless a page explicitly records a verified implementation status.

> [!NOTE]
> EVIDENTIA is an academic prototype. Keep planned, implemented and verified capabilities clearly distinguished.

## Start here

| Order | Document | Purpose |
|---|---|---|
| 1 | [Project Overview](PROJECT_OVERVIEW.md) | Problem statement, objectives, module scope and technology decisions |
| 2 | [System Architecture](architecture/ARCHITECTURE.md) | System components, security boundaries and evidence lifecycle flows |
| 3 | [Development Workflow](DEVELOPMENT_WORKFLOW.md) | Issue-to-release collaboration process |
| 4 | [Branch Protection](BRANCH_PROTECTION.md) | Live GitHub ruleset status and intended policy |
| 5 | [Commit Convention](COMMIT_CONVENTION.md) | Commit message format, types and scopes |

## Documentation map

```mermaid
flowchart TD
    A["EVIDENTIA Documentation"] --> B["Project Overview"]
    A --> C["Architecture"]
    A --> D["Development Workflow"]
    A --> E["Repository Governance"]
    E --> F["Branch Protection"]
    E --> G["Commit Convention"]
    D --> H["CONTRIBUTING.md"]
    A --> I["SECURITY.md"]
```

## Architecture assets

- [System architecture diagram](assets/evidentia-system-architecture.svg) — editable vector diagram used in the README and architecture guide.

## Module-level guides

Each implementation area has a short README that defines its current responsibility and guardrails:

- [Frontend](../frontend/README.md)
- [Backend](../backend/README.md)
- [Database](../database/README.md)
- [Evidence storage](../storage/README.md)
- [Infrastructure](../infrastructure/README.md)
- [Optional AI extension](../ai-extension/README.md)

These are foundation documents. Add setup commands, APIs, schema details, screenshots and operational examples as the corresponding components are implemented and tested.

## Documentation conventions

- Use descriptive headings and relative links so pages work from GitHub.
- Use tables for compact reference information and Mermaid for process or sequence diagrams.
- Add screenshots only when they show a real, sanitised application state.
- Mark planned and implemented capabilities explicitly.
- Never include real evidence, personal data, secrets, private keys or unsanitised logs.
- Update the relevant page in the same pull request as a material behaviour, API, schema or security change.
