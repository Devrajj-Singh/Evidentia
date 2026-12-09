# Branch Protection Policy

This document records the intended protection configuration for EVIDENTIA. The rules below must be applied in GitHub repository settings; documenting a rule does not activate it.

## Branch model

- `main`: stable branch. Changes arrive only through reviewed pull requests from `develop).
- `develop`: team integration branch. Feature and fix branches merge here through pull requests.
- `feature/*`, `fix/*), and `docs/*`: short-lived working branches.

## Ruleset A — Protect main

Create a repository ruleset named **Protect main**.

- Enforcement status: Active.
- Target branch: Include pattern `main`.
- Bypass list: Empty (no bypass actors).
- Require a pull request before merging.
- Required approvals: 1.
- Dismiss stale approvals when new commits are pushed.
- Require conversation resolution before merging.
- Block force pushes.
- Restrict deletions.
- Do not allow bypassing these rules.

Team convention: only the Project Coordinator should open release pull requests from `develop` to `main), after integration and review.

## Ruleset B — Protect develop

Create a repository ruleset named **Protect develop**.

- Enforcement status: Active.
- Target branch: Include pattern `develop`.
- Bypass list: Empty.
- Require a pull request before merging.
- Required approvals: 1.
- Dismiss stale approvals when new commits are pushed.
- Require conversation resolution before merging.
- Block force pushes.
- Restrict deletions.
- Do not allow bypassing these rules.

## Do not require CI status checks yet

The frontend and backend scaffolds and CI workflows have not been added. Do not select required status checks until stable CI jobs exist and have reported successful runs. Add the exact check names later.

## Recommended repository merge settings

- Allow squash merging.
- Optionally disable merge commits and rebase merging to keep history consistent.
- Require linear history only after the allowed merge methods are configured accordingly.
- Delete head branches automatically after pull request merges.

## Apply the rules in GitHub

1. Open repository **Settings**.
2. Under **Rules**, choose **Rulesets**.
3. Select **New ruleset → New branch ruleset**.
4. Create **Protect main** using the settings above.
5. Repeat for **Protect develop**.
6. Confirm each ruleset is Active and has no bypass actors.
7. Check that the branch list marks both `main` and `develop` as protected.

## Review workflow

1. Contributors branch from the latest `develop`.
2. They push only to their own feature/fix/docs branch.
3. They open a pull request targeting `develop`.
4. At least one other teammate reviews and approves it.
5. All review conversations are resolved before merge.
6. The Project Coordinator integrates and validates the release.
7. A release pull request from `develop` to `main` is reviewed and merged.

## Later hardening

After CI is implemented, consider requiring backend tests, frontend checks, dependency review and code scanning before merge. Enable secret scanning and push protection where available. Never make an unstable or unverified CI job a required check.
