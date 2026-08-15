# Security Policy

Thank you for helping keep **skills-introduction-to-github** and its users safe.

> **Note:** This repository is a personal learning/practice repository based on the
> GitHub Skills "Introduction to GitHub" course. It is not intended for production
> use, but security reports are still welcome and appreciated.

## Supported Versions

Only the latest commit on the `main` branch is supported and maintained.

| Version | Supported          |
| ------- | ------------------ |
| `main` (latest) | :white_check_mark: |
| Older branches / forks | :x: |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Instead, report them privately using GitHub's built-in reporting tool:

- [Open a private security advisory](https://github.com/Edmund-Kueh/skills-introduction-to-github/security/advisories/new)

If private vulnerability reporting is unavailable, contact the repository owner
directly through their GitHub profile: [@Edmund-Kueh](https://github.com/Edmund-Kueh).

### What to include

To help triage the report quickly, please include as much of the following as you can:

- The type of issue (e.g. exposed credential, workflow injection, dependency vulnerability)
- The affected file(s), branch, and commit SHA
- Step-by-step instructions to reproduce the issue
- Proof-of-concept code or a screenshot, if applicable
- The potential impact, and how an attacker might exploit it
- Any suggested fix or mitigation

## What to Expect

| Stage | Target |
| ----- | ------ |
| Acknowledgement of your report | Within 5 business days |
| Initial assessment and severity triage | Within 10 business days |
| Fix, mitigation, or decision to close | Severity-dependent; critical issues are prioritised |

You will receive updates as the report moves through triage and remediation. If a
report is declined, the reasoning will be explained.

## Disclosure Policy

This project follows **coordinated disclosure**. Please give a reasonable window for
a fix to be released before publishing any details publicly. Reporters are credited
in the resulting security advisory unless they ask to remain anonymous.

## Scope

**In scope**

- Source code and configuration in this repository
- GitHub Actions workflows under `.github/workflows/`
- Accidentally committed secrets, tokens, or credentials

**Out of scope**

- Vulnerabilities in third-party dependencies (please report those upstream to the
  maintaining project)
- Issues in the GitHub platform itself — report those to
  [GitHub's Bug Bounty program](https://bounty.github.com/)
- Social engineering, phishing, or physical attacks
- Denial-of-service testing against GitHub infrastructure

## Security Best Practices Used Here

- Secrets are stored in GitHub Actions secrets, never committed to the repository
- Dependabot alerts are enabled for dependency vulnerabilities
- Branch protection and pull request review are used on `main`

---

_Last updated: 2026-08-15_
