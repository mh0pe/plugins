---
name: github
description: Triage and orient GitHub repository, pull request, and issue work through the connected GitHub app. Use when the user asks for general GitHub help, wants PR or issue summaries, asks to create an issue or pull request, or needs repository context before choosing a more specific GitHub workflow.
---

# GitHub

## Overview

Use this skill as the umbrella entrypoint for general GitHub work in this plugin. It should decide whether the task stays in repo and PR triage or should be handed off to a more specific review, CI, or publish workflow.

This plugin is intentionally hybrid:

- Prefer the GitHub app from this plugin for repository, issue, pull request, comment, label, reaction, and PR creation workflows.
- Use local `git` and `gh` only when the connector does not cover the job well, especially for current-branch PR discovery, branch creation, commit and push, `gh auth status`, and GitHub Actions log inspection.
- Keep connector state and local checkout context aligned. If the request is about the current branch, resolve the local repo and branch before acting.

Once the intent is clear, route to the specialist skill immediately and do not keep broad GitHub triage in scope longer than needed.

## Connector-First Responsibilities

Handle these directly in this skill when the request does not need a narrower specialist workflow:

- repository orientation once the repo, PR, issue, or local checkout is identified
- recent PR or issue triage
- PR metadata summaries
- PR patch inspection
- PR comments, labels, and reactions
- issue lookup and summarization
- issue creation when the repository has issues enabled
- PR creation after a branch is already pushed

Prefer the GitHub app from this plugin for those flows because it provides structured PR, issue, and review-adjacent data without depending on a local checkout. If the repository is not already identifiable from the user request or local git context, ask for the repo instead of pretending there is a repo-search flow that may not exist.

## Creation Template Preflight

Before creating an issue or pull request, discover and follow the target repository's effective template:

1. Resolve the exact target repository and its default branch. For an issue, verify that issues are enabled. For a pull request, verify that the target accepts pull requests and resolve the base repository and branch separately from the pushed head branch, especially when the head is on a fork.
2. Ask GitHub for the effective Markdown templates when the available tools support it:
   - Prefer the server-resolved `repository.issueTemplates` or `repository.pullRequestTemplates` GraphQL fields, through the connector when available or `gh api graphql` otherwise. These fields account for repository precedence and inherited templates from a public `<owner>/.github` repository.
   - For issues, separately enumerate `.github/ISSUE_TEMPLATE/` on the target's default branch and read `config.yml` plus each `*.yml` issue form. If that directory has no files, inspect the same directory in the public `<owner>/.github` repository. Any file in the target directory suppresses the owner's entire default issue-template directory; do not merge the two sets.
   - Also check for query-addressable Markdown issue templates in an `ISSUE_TEMPLATE/` subdirectory under the repository root or `docs/` when they are not present in the effective result.
3. If effective template fields are unavailable, inspect the documented paths directly:
   - For an issue, check `.github/ISSUE_TEMPLATE/`, `ISSUE_TEMPLATE/`, and `docs/ISSUE_TEMPLATE/`.
   - For a pull request, check case-insensitively named `pull_request_template` files and `PULL_REQUEST_TEMPLATE/` subdirectories in precedence order: `.github/`, the repository root, then `docs/`.
   - For issues, inspect the public `<owner>/.github` repository's default issue directory whenever the target's `.github/ISSUE_TEMPLATE/` directory has no files, even if the target has query-only templates under the root or `docs/`.
   - For pull requests, repeat the lookup in the public `<owner>/.github` repository only when the target has no applicable pull request template.
4. Select the effective template that matches the request:
   - Use the sole applicable template when there is only one.
   - When there are several, compare their names, descriptions, and configured purpose to the request. Ask the user only when the intended template remains ambiguous.
   - For pull requests, resolve a canonical `pull_request_template` by `.github/`, root, then `docs/` precedence. Treat files inside a `PULL_REQUEST_TEMPLATE/` directory as explicit alternatives rather than peer canonical defaults; use a matching alternative when the request clearly selects it.
   - Honor `config.yml`. If blank issues are disabled, do not create an untemplated issue. If a configured contact link is the correct destination, direct the user there instead of creating an issue.
5. Compose the title, body, issue type, labels, assignees, and projects from the selected template:
   - Preserve its headings, HTML comments, prompts, ordering, and checklists. Fill each applicable section and mark optional sections `N/A` only when that is honest.
   - For a Markdown issue template, parse and remove its YAML frontmatter from the body. Use supported frontmatter values such as the title prefix, issue type, labels, and assignees as creation metadata; do not publish chooser-only keys such as `name` and `about`.
   - For an issue form, omit display-only `type: markdown` blocks from the submitted answers. Serialize input labels and responses in form order, include every required response, preserve a textarea's `render` language in a fenced code block, and apply configured title, issue type, labels, assignees, and projects when supported and authorized.
   - Retrofit any user-provided draft into the template instead of replacing either the draft or the template with a new outline.
6. If required form controls, routing, or metadata cannot be represented faithfully through the available creation tool, stop before creating the issue and direct the user to the selected GitHub web form.
7. If no template applies and repository policy permits a blank item, use a concise custom body. Re-check the rendered title, body, and supported metadata against the selected template immediately before the create call.

## Routing Rules

1. Resolve the operating context first:
   - If the user provides a repository, PR number, issue number, or URL, use that.
   - If the request is about "this branch" or "the current PR", resolve local git context and use `gh` only as needed to discover the branch PR.
   - If the repository is still ambiguous after local inspection, ask for the repo identifier.
2. Classify the request before taking action:
   - `repo or PR triage`: summarize PRs, issues, patches, comments, labels, reactions, or repository state
   - `review follow-up`: unresolved review threads, requested changes, or inline review feedback
   - `CI debugging`: failing checks, Actions logs, or CI root-cause analysis
   - `publish changes`: create or switch branches, stage changes, commit, push, and open a draft PR
3. Route to the specialist skill as soon as the category is clear:
   - Review comments and requested changes: `../gh-address-comments/SKILL.md`
   - Failing GitHub Actions checks: `../gh-fix-ci/SKILL.md`
   - Commit, push, and open PR: `../yeet/SKILL.md`
4. Keep the hybrid model consistent after routing:
   - connector first for PR and issue data
   - local `git` and `gh` only for the specific gaps the connector does not cover

## Default Workflow

1. Resolve repository and item scope.
2. Decide whether the task stays in this connector-backed workflow or needs a specialist skill, and route immediately when it becomes review follow-up, CI debugging, or a full publish workflow.
3. For work that remains here, gather structured PR or issue context through the GitHub app from this plugin.
4. For an issue or pull request creation that remains here, run the creation template preflight before drafting or creating it.
5. Perform the requested triage or write action.
6. End with a clear summary of what was inspected, what changed, and what remains.

## Output Expectations

- For triage requests, return a concise summary of the repository, PR, or issue state and the next likely action.
- For mixed requests, tell the user which specialist path you are taking and why.
- For connector-backed write actions, restate the exact PR, issue, label, or reaction target before applying the change.
- Never imply that GitHub Actions logs are available through the connector alone. That remains a `gh` workflow.

## Examples

- "Use GitHub to summarize the open PRs in this repo and tell me what needs attention."
- "Help with this PR."
- "Review the latest comments on PR 482 and tell me what is actionable."
- "Open a bug issue for this regression."
- "Debug the failing checks on this branch."
- "Commit these changes, push them, and open a draft PR."
