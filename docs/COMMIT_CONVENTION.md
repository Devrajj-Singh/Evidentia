# EVIDENTIA Commit Message Convention

EVIDENTIA uses a Conventional-Commits-inspired format. This is a team convention, not an enforced rule until a commit-message lint check is added.

## Format
```text
<type>(<scope>): <short imperative summary>
```

Examples:
```text
feat(evidence): add evidence intake endpoint
fix(storage): reject invalid object references
security(audit): sign audit checkpoints
test(integrity): verify hash after retrieval
docs(workflow): explain pull request process
refactor(api): extract evidence service
chore(deps): update backend dependencies
```

## Allowed types

| Type | Use |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fix |
| `security` | Security hardening or vulnerability fix |
| `test` | Tests |
| `docs` | Documentation |
| `refactor` | Internal restructuring without intended behaviour change |
| `perf` | Performance improvement |
| `build` | Build system or package configuration |
| `ci` | Continuous-integration workflows |
| `chore` | Maintenance and repository housekeeping |
| `revert` | Reverting an earlier commit |

## Suggested scopes
- Frontend: `ui`, `dashboard`, `auth-ui`
- Backend: `api`, `auth`, `evidence`, `custody`, `audit`, `reports`
- Database: `db`, `migration`, `schema`
- Storage/security: `storage`, `integrity`, `crypto`
- Optional AI: `ai`, `retrieval`, `embeddings`
- Repository: `ci`, `deps`, `docs`, `workflow`

## Writing rules
1. Use the imperative mood: add, fix, prevent, document, verify.
2. Keep the subject concise and specific.
3. Do not end the subject with a period.
4. Prefer one logical change per commit.
5. Avoid vague subjects such as "updates", "changes", "final code" or "misc fixes".
6. Never include secrets, personal information or real evidence in commit messages.
7. Use the commit body for context and implementation trade-offs.
8. Reference issues when useful, e.g. `Refs #24`.

## Breaking changes
Mark a breaking change with `!` after the type/scope and explain it in the body:

```text
feat(api)!: rename evidence upload response fields

BREAKING CHANGE: clients must now read the object reference from
storage_object_key instead of file_path.
```

## EVIDENTIA examples
```text
feat(evidence): register evidence metadata
feat(custody): record evidence transfer events
fix(integrity): reject mismatched evidence hashes
security(storage): restrict evidence object access
test(crypto): cover AES-GCM authentication failures
docs(database): add evidence ER diagram
refactor(api): separate evidence routes from services
ci(backend): run pytest on pull requests
```

## Optional local commit template
Run from the repository root:

```bash
git config commit.template .gitmessage
```

Git prefills a message when `git commit` runs. Remove instructional comment lines before saving the final message.
