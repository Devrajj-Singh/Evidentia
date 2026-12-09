# Branch Protection Policy

This document records the intended configuration. Writing a policy here does not activate GitHub branch protection; rulesets must be created and enabled in repository Settings.

## Branch model
- `main`: stable branch. Normal changes arrive through reviewed release PRs from `develop`.
- `develop`: shared integration branch. Feature, fix, security, test and docs branches merge here through PRs.
- `feature/*`, `fix/*`, `security/*`, `test/*` and `docs/*`: short-lived working branches.

## Current repository status (verified December 9, 2026)

- The **Protect Main** repository ruleset is active, and GitHub reports `main` as protected.
- No **Protect develop** ruleset is currently listed, and GitHub reports `develop` as unprotected.
- Until Protect develop is activated, the no-direct-push policy for `develop` is a team convention rather than an enforced GitHub restriction.

After configuring Protect develop, verify it appears as Active in Settings → Rules → Rulesets and confirm that GitHub marks `develop` as protected.

## Ruleset A — Protect main
Create a repository ruleset named **Protect main**.
- Enforcement: Active.
- Target: Include pattern `main`.
- Bypass list: Empty.
- Require a pull request before merging.
- Require at least 1 approving review.
- Dismiss stale approvals when new commits are pushed.
- Require conversation resolution before merging.
- Block force pushes.
- Restrict deletions.
- Do not allow bypassing these rules.

Only the Project Coordinator coordinates release PRs from `develop` to `main`, after integration and verification.

## Ruleset B — Protect develop
Create a repository ruleset named **Protect develop**.
- Enforcement: Active.
- Target: Include pattern `develop`.
- Bypass list: Empty.
- Require a pull request before merging.
- Require at least 1 approving review.
- Dismiss stale approvals when new commits are pushed.
- Require conversation resolution before merging.
- Block force pushes.
- Restrict deletions.
- Do not allow bypassing these rules.

## Do not require CI status checks yet
The frontend and backend scaffolds and CI workflows are not in place. Do not select required status checks until stable CI jobs exist and have reported successful runs.

## Recommended merge settings
- Allow squash merging.
- Consider disabling merge commits and rebase merging.
- Require linear history only after merge methods are configured accordingly.
- Delete head branches automatically after PR merges.

## Apply the rules in GitHub
1. Open repository **Settings**.
2. Under **Rules**, choose **Rulesets**.
3. Select **New ruleset → New branch ruleset**.
4. Create **Protect main** using the settings above.
5. Repeat for **Protect develop**.
6. Confirm each ruleset is Active and has no bypass actors.
7. Verify both branches are shown as protected.

## Review workflow
1. Contributors branch from the latest `develop`.
2. They push only to their own feature, fix, security, test or docs branch.
3. They open a PR targeting `develop`.
4. At least one other teammate reviews and approves it.
5. Review conversations are resolved before merge.
6. The Project Coordinator integrates and validates the release.
7. A release PR from `develop` to `main` is reviewed and merged.

## Later hardening
After CI is implemented, require backend tests, frontend checks and applicable security/dependency checks before merge. Enable secret scanning and push protection where available. Never make an unstable or unverified CI job a required check.
