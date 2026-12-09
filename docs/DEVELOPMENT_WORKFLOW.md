# EVIDENTIA Development Workflow

This guide defines how work moves from an issue to a reviewed change and then into a stable release.

## Workflow overview

```mermaid
flowchart TD
    A["Create or select a GitHub issue"] --> B["Branch from latest develop"]
    B --> C["Implement one focused change"]
    C --> D["Run relevant local checks"]
    D --> E["Commit using the agreed convention"]
    E --> F["Push working branch"]
    F --> G["Open PR targeting develop"]
    G --> H["Teammate review"]
    H --> I{"Approved and conversations resolved?"}
    I -- No --> C
    I -- Yes --> J["Merge into develop"]
    J --> K["Integration and release verification"]
    K --> L["Coordinator opens release PR"]
    L --> M["Review and merge into main"]
```

## 1. Start with an issue

1. Check whether a related issue already exists.
2. Create a bug, feature or task issue using the repository issue forms.
3. Describe the objective, scope, acceptance criteria and dependencies.
4. Assign an owner and apply relevant labels.
5. Keep one issue focused on one deliverable.

Never put real evidence, personal data, credentials or private keys in issues.

## 2. Create a working branch

Start from the latest `develop` branch:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/backend-evidence-intake
```

Branch naming:

| Prefix | Use |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `security/` | Security improvements |
| `test/` | Test-only changes |
| `docs/` | Documentation |
| `chore/` | Tooling and maintenance |

Examples: `feature/backend-evidence-intake`, `fix/storage-object-reference`, `security/audit-checkpoint-signing`.

Never use `main` or `develop` as a personal working branch.

## 3. Commit focused changes

Use `<type>(<scope>): <short imperative summary>`. See [Commit Message Convention](COMMIT_CONVENTION.md).

Before committing:

```bash
git status
git diff --check
git diff
```

Stage specific files rather than blindly staging everything when local evidence, secrets or generated files may exist.

## 4. Push and open a pull request

```bash
git push -u origin feature/backend-evidence-intake
```

On GitHub:

1. Open **Pull requests → New pull request**.
2. Set **base** to `develop`.
3. Set **compare** to your feature branch.
4. Use a title such as `feat(evidence): add evidence intake endpoint`.
5. Fill in the PR template.
6. Link the tracking issue with `Closes #123` when the PR fully resolves it.
7. Request review from another teammate.
8. Use a draft PR until implementation and tests are ready.

Do not target `main` for normal feature work.

## 5. What every PR must explain

| Section | What to record |
|---|---|
| Summary | What changed and why |
| Testing | Exact commands, test counts and manual verification |
| Database impact | Schema changes, migrations, constraints and compatibility |
| API impact | Routes, payloads, status codes or errors changed |
| Security impact | Permissions, file validation, encryption, key handling and audit behaviour |
| Follow-ups | Limitations intentionally deferred |

Never claim tests passed if they were not run. Mark unrun checks as **Not run**.

## 6. Review and merge

Reviewers check the diff, linked issue, correctness, maintainability, tests, documentation, migrations, API compatibility, authorisation and evidence preservation.

Team rules:

- A contributor must not approve their own PR.
- Obtain at least one approval from another teammate.
- Resolve review conversations before merging.
- Prefer squash merging for focused feature PRs.
- Delete the feature branch after merge.

## 7. Keep a branch up to date

If `develop` changes while a feature is in progress:

```bash
git fetch origin
git switch feature/backend-evidence-intake
git merge origin/develop
```

Resolve conflicts carefully, run relevant tests again and push the updated branch. Do not force-push shared branches.

## 8. Release to main

Only the Project Coordinator coordinates release PRs:

```text
base: main
compare: develop
```

Before release, confirm intended changes are in `develop`, tests and reviews are complete, documentation is current, known limitations are recorded, and no secrets or real evidence are included.

The `main` branch represents the stable project state.

## 9. CI policy

CI workflows will be added after frontend/backend manifests and test commands exist. Do not configure required status checks using guessed job names. Once workflows are stable, make relevant checks required in branch rulesets.

## 10. Security and data handling

- Do not commit real evidence or confidential records.
- Use synthetic evidence fixtures for tests.
- Do not store secrets in source files or `.env.example`.
- Check permissions on the backend for every protected resource operation.
- Preserve original evidence bytes and process working copies.
- Report vulnerabilities privately using [SECURITY.md](../SECURITY.md).
