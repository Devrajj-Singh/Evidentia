# Branch Protection Policy

This document separates the **currently observed GitHub configuration** from the **team's intended target policy**. A written policy does not activate or modify GitHub settings.

> [!IMPORTANT]
> Status below was checked on **December 9, 2026**. Re-check GitHub Settings → Rules → Rulesets whenever repository protections are changed.

## Branch model

| Branch | Purpose | Expected workflow |
|---|---|---|
| `main` | Stable project state | Reviewed release pull requests from `develop` |
| `develop` | Shared integration branch | Reviewed feature, fix, security, test and documentation PRs |
| `feature/*`, `fix/*`, `security/*`, `test/*`, `docs/*`, `chore/*` | Short-lived working branches | Branch from the latest `develop`; merge back through a PR |

## Live GitHub configuration

| Control | `main` — observed state |
|---|---|
| Ruleset | **Protect Main** |
| Enforcement | Active |
| Target | Default branch (`main`) |
| Pull request required | Yes |
| Required approvals | 1 |
| Dismiss stale approvals after new pushes | Enabled |
| Require review-thread resolution | **Disabled** |
| Block force pushes | Enabled (non-fast-forward updates blocked) |
| Restrict deletions | Enabled |
| Bypass actors | **2 GitHub App integrations** have `always` bypass mode |
| Current user bypass | Never |
| Allowed merge methods | Merge, squash and rebase |
| Additional approval for unattributed changes | Enabled |

- GitHub reports `main` as protected.
- No **Protect Develop** ruleset is currently listed.
- GitHub reports `develop` as unprotected. Until a ruleset is created and activated, the no-direct-push rule for `develop` is a team convention rather than an enforced GitHub restriction.

> [!WARNING]
> The live `Protect Main` ruleset does **not** yet match every target-policy item below: review-thread resolution is not required, two integration bypass actors exist, and all three merge methods are allowed. Do not describe these target settings as already enabled.

## Intended target policy

Apply the following target configuration to both `main` and `develop`, adjusting the target branch pattern for each ruleset.

| Rule | Intended setting |
|---|---|
| Enforcement | Active |
| Pull request before merge | Required |
| Approving reviews | At least 1 approval from another teammate |
| Stale approvals | Dismiss when new commits are pushed |
| Review conversations | Require resolution before merge |
| Force pushes | Block |
| Branch deletion | Restrict |
| Bypass list | Empty |
| Merge strategy | Prefer squash merging; disable unused merge methods if the team agrees |

### Protect Main

The **Protect Main** ruleset already exists and is active. Review its live settings against the target policy above; do not create a duplicate ruleset.

### Protect Develop

Create a repository ruleset named **Protect Develop** with target branch pattern `develop` and the intended target settings above.

## Apply and verify the policy

1. Open repository **Settings**.
2. Under **Rules**, open **Rulesets**.
3. Review the existing **Protect Main** ruleset and reconcile any differences with the target policy.
4. Create **Protect Develop** for the `develop` branch.
5. Confirm both rulesets show **Active**.
6. Confirm the bypass list matches the agreed policy.
7. Confirm GitHub reports both `main` and `develop` as protected.

## Contributor review workflow

1. Contributors branch from the latest `develop`.
2. They push only to their own working branch.
3. They open a pull request targeting `develop`.
4. At least one other teammate reviews and approves the change.
5. Review conversations are resolved before merge.
6. The Project Coordinator coordinates integration and release verification.
7. A release PR from `develop` to `main` is reviewed and merged.

## Merge and CI settings

- Prefer squash merging for focused changes.
- Disable merge commits or rebase merging only after the team agrees and updates repository settings.
- Do not require CI status checks until stable frontend/backend workflows exist and have reported successful runs.
- Once CI is established, require relevant backend tests, frontend checks and applicable security/dependency checks.
- Enable secret scanning and push protection where available.

## Later hardening

Review code-owner requirements, last-push approval and automated dependency/security checks once the codebase and team review process mature. Never require an unstable or unverified CI job.
