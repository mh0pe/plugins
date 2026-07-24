---
name: "yeet"
description: "Publish local changes to GitHub by confirming scope, committing intentionally, pushing the branch, and opening a draft PR through the GitHub app from this plugin, with `gh` used only as a fallback where connector coverage is insufficient."
---

# GitHub Publish Changes

## Overview

Use this skill only when the user explicitly wants the full publish flow from the local checkout: branch setup if needed, staging, commit, push, and opening a pull request.

This workflow is hybrid:

- Use local `git` for branch creation, staging, commit, and push.
- Prefer the GitHub app from this plugin for pull request creation after the branch is on the remote.
- Use `gh` as a fallback for current-branch PR discovery, auth checks, or PR creation when the connector path cannot infer the repository or head branch cleanly.

## Prerequisites

- Require GitHub CLI `gh`. Check `gh --version`. If missing, ask the user to install `gh` and stop.
- Require authenticated `gh` session. Run `gh auth status`. If not authenticated, ask the user to run `gh auth login` (and re-run `gh auth status`) before continuing.
- Require a local git repository with a clean understanding of which changes belong in the PR.

## Naming conventions

- Branch: `codex/{description}` when starting from main/master/default.
- Commit: `{description}` (terse).
- PR title: `[codex] {description}` summarizing the full diff.

## Workflow

1. Confirm intended scope.
   - Run `git status -sb` and inspect the diff before staging.
   - If the working tree contains unrelated changes, do not default to `git add -A`. Ask the user which files belong in the PR.
2. Determine the branch strategy.
   - If on `main`, `master`, or another default branch, create `codex/{description}`.
   - Otherwise stay on the current branch.
3. Stage only the intended changes.
   - Prefer explicit file paths when the worktree is mixed.
   - Use `git add -A` only when the user has confirmed the whole worktree belongs in scope.
4. Commit tersely with the confirmed description.
5. Run the most relevant checks available if they have not already been run.
   - If checks fail due to missing dependencies or tools, install what is needed and rerun once.
6. Push with tracking: `git push -u origin $(git branch --show-current)`.
7. Resolve the pull request target and prepare its template-backed body.
   - Resolve the base repository separately from the push remote. A branch pushed to a fork normally targets the upstream repository.
   - Derive `head_branch` from `git branch --show-current`.
   - Derive `head_owner` from the repository that received the push. For a cross-fork pull request, keep the head qualified as `<head-owner>:<head-branch>`.
   - Derive `base_branch` from the user request when specified; otherwise use the target repository's default branch, for example via `gh repo view --json defaultBranchRef`.
   - Verify that the target repository accepts pull requests before preparing the create call.
   - Prefer GitHub's server-resolved `repository.pullRequestTemplates` GraphQL field, through the connector when available or `gh api graphql` otherwise. It accounts for repository precedence and inherited templates from a public `<owner>/.github` repository.
   - If the effective template field is unavailable, inspect case-insensitively named `pull_request_template` files and `PULL_REQUEST_TEMPLATE/` subdirectories on the target's default branch in precedence order: `.github/`, the repository root, then `docs/`. If none applies, repeat the lookup in the public `<owner>/.github` repository.
   - Resolve a canonical `pull_request_template` by `.github/`, root, then `docs/` precedence. Treat files inside a `PULL_REQUEST_TEMPLATE/` directory as explicit alternatives; use one when it clearly matches the change, and ask the user only when the intended alternative remains ambiguous.
   - Preserve the selected template's headings, HTML comments, prompts, ordering, and checklists. Retrofit the intended PR description into it, fill every applicable section, and mark an optional section `N/A` only when that is honest.
   - If no template applies, prepare a concise custom body that meets the PR body expectations below.
   - Re-check the rendered title and body against the selected template immediately before creating the PR.
8. Open a draft PR with the prepared body.
   - Prefer the GitHub app from this plugin for PR creation after the push succeeds.
   - Derive `repository_full_name` from the resolved base repository, not automatically from the push remote.
   - For a user-owned fork, prefer `gh pr create` when the connector cannot encode cross-repository head semantics cleanly.
   - For an organization-owned fork, do not use `gh --head <organization>:<branch>` because GitHub CLI does not support organization names there. Use a connector or REST creation path that accepts the explicit head repository and branch, or stop and explain the blocker if none is available.
   - For a user-owned cross-fork pull request, fall back to `gh pr create --draft --repo <base-repository> --base <base-branch> --head <head-owner>:<head-branch> --title <title> --body-file <body-file>`. Omit `<head-owner>:` only for a same-repository head.
   - Write the prepared PR body to a temp file with real newlines when using CLI fallback so the markdown renders cleanly. Use that same prepared content for connector-based creation.
9. Summarize the result with branch name, commit, PR target, selected template or explicit no-template result, validation, and anything the user still needs to confirm.

## Write Safety

- Never stage unrelated user changes silently.
- Never push without confirming scope when the worktree is mixed.
- Default to a draft PR unless the user explicitly asks for a ready-for-review PR.
- If the repository does not appear to be connected to an accessible GitHub remote, stop and explain the blocker before making assumptions.

## PR Body Expectations

Treat an applicable pull request template as the body contract. Do not replace it with a custom outline or discard a body the user already supplied; map the available information into the template while preserving its structure and instructions.

When no template applies, use real Markdown prose and cover:

- what changed
- why it changed
- the user or developer impact
- the root cause when the PR is a fix
- the checks used to validate it
