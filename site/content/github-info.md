# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Latest GitHub Updates

### Secret scanning now covers GitHub Actions workflow logs

Secret scanning now flags supported provider secrets that stay visible in workflow logs. Actions already masks many credentials, so these alerts catch the ones that slip past masking.

- Filter your repository's secret scanning alerts by `location:actions-logs` to find them.
- Alerts don't remove the credential from the log. Rotate it and check other runs of the same workflow.
- Only runs that complete after you enable the feature are scanned.
- Requires GitHub Secret Protection or GitHub Advanced Security on GitHub Enterprise Cloud.

*Source: [GitHub Changelog](https://github.blog/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/), December 8, 2026*

### Dependabot self-hosted runners need Docker 23 or higher

Starting February 1, 2027, Dependabot updates on self-hosted runners that use Docker require Docker Engine 23.0.0 or higher. Jobs on older versions will fail once the requirement takes effect.

- Check the Docker Engine version on your runners now and upgrade if needed.
- Air-gapped instances that manually pull Dependabot images must also run Docker 23.0.0 or higher.

*Source: [GitHub Changelog](https://github.blog/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/), December 8, 2026*

### Secure a public repository in two minutes with gh secure

`gh secure` is a free command line extension that turns on core security settings for a public repository in one pass.

*Source: [GitHub Blog](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/), December 8, 2026*

## Workflow examples to explore

### Start agentic workflows from small examples

The `awesome-copilot` repository keeps example workflows in its `workflows` folder. The daily issues report example shows the core pattern: a schedule trigger, read-only permissions, and a safe output that creates a result. Copy a small example, then narrow its permissions and outputs for your repository.

*Source: [awesome-copilot workflows](https://github.com/github/awesome-copilot/tree/main/workflows), example `daily-issues-report.md`*

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.
