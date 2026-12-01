---
title: Why we pin dependencies
date: 2026-12-01
description: Exact versions, a lockfile and SHA-pinned GitHub Actions, and what the tj-actions/changed-files incident teaches a first CI pipeline.
---
You have just set up your first CI pipeline. It runs, it is green, and it uses code that other people wrote and can change. Pinning is how you decide when that code changes for you.

## What pinning means

- **Exact versions.** Write `1.4.2` in your manifest, not `^1.4.0` or `latest`. A range lets a new release into your build without you choosing it.
- **A lockfile.** Commit `package-lock.json` (or the equivalent for your language) and install from it, for example with `npm ci`. The lockfile records the exact version of every transitive dependency too.
- **Actions pinned to a full commit SHA.** In a workflow, `uses: some/action@v4` follows a tag. Tags can be moved. `uses: some/action@<40-character-sha>` points at one fixed commit.

## The March 2025 example

In March 2025, the widely used GitHub Action `tj-actions/changed-files` was compromised (CVE-2025-30066). The attacker changed existing version tags so that they pointed at a malicious commit. Workflows that referenced those tags ran the new code on their next run, with no change in their own repository. The malicious code printed secrets from the runner's memory into the workflow logs, and in public repositories anyone could read those logs.

Workflows pinned to a full commit SHA kept running the old, clean commit. Nobody had to notice the attack in time. The pin did the work.

CISA described the incident and the recommended response in its alert: https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction

## What to do this week

1. Replace version ranges with exact versions and commit your lockfile.
2. Replace every action tag in `.github/workflows/` with a full commit SHA. Add a comment with the human-readable version, such as `# v4.1.0`.
3. Let a tool like Dependabot propose updates, and read each one before you merge it.

Pinning does not make a dependency safe. It makes every change to it a decision that you make, and that you can review.
