# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Latest GitHub Updates

### Secure your repository in two minutes with gh secure

`gh secure` is a free GitHub CLI extension that turns on the core security settings for a public repository in one pass. It's a quick way to set a secure baseline for a public repository.

Source: GitHub Blog, December 8, 2026 · [Read the post](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/)

### Secret scanning now covers GitHub Actions workflow logs

Secret scanning alerts for GitHub Actions workflow logs are now generally available. After a workflow run completes, secret scanning checks its logs for supported secret patterns. Filter alerts with `location:actions-logs`. Only runs that complete after you enable the feature are scanned. Rotate any credential you find, since alerts don't remove it from the logs.

Source: GitHub Changelog, December 8, 2026 · [Read the changelog](https://github.blog/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/)

### Dependabot alerts pause on inactive repositories

GitHub now turns off Dependabot alerts on most repositories with no activity in the past year. Existing alerts are archived, not deleted. A push, or turning alerts on in repository settings, restores them and restarts the one-year clock. Repositories with an enforced security configuration that enables Dependabot alerts keep them on.

Source: GitHub Changelog, December 8, 2026 · [Read the changelog](https://github.blog/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/)

## Awesome Copilot workflows

Awesome Copilot's workflows folder has ready-to-adapt examples. Each file is Markdown with YAML frontmatter that sets the trigger, permissions, and safe outputs, followed by a plain-language task for the agent. Review those settings before you adopt one.

### Daily Issues Report

Runs on weekdays and creates a GitHub issue that summarizes new issues from the last 24 hours, issues closed or resolved, and stale issues that need attention. Its safe output uses the `[daily-report]` title prefix and the `report` label.

Source: Awesome Copilot workflows · [daily-issues-report.md](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md)

### Weekly Comment Sync

Runs weekly to find stale code comments and README snippets. It edits only text, never executable logic, and opens at most one draft pull request with the `[ai]` title prefix.

Source: Awesome Copilot workflows · [weekly-comment-sync.md](https://github.com/github/awesome-copilot/blob/main/workflows/weekly-comment-sync.md)

### OSS Release Compliance Checker

Runs when an issue is opened, when the `ospo-release-check` label is added, or when started manually. It checks a target repository for LICENSE, README, CODEOWNERS, CONTRIBUTING, SUPPORT, code of conduct, and SECURITY files, reviews security settings, and posts one compliance report as an issue comment. Every newly opened issue triggers it, so consider narrowing the trigger before you adopt it.

Source: Awesome Copilot workflows · [ospo-release-compliance-checker.md](https://github.com/github/awesome-copilot/blob/main/workflows/ospo-release-compliance-checker.md)
