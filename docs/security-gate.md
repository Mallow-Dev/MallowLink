# Security Gate

This repository uses the Mallow-Dev Security Gate standard (`org-governance/standards/security-gate.md`).
It does not use GitHub Advanced Security, CodeQL, GitHub secret scanning or SARIF upload.

`.github/workflows/security-gate.yml` publishes one aggregate check named exactly `Security Gate`:

| Scanner | Scope |
| --- | --- |
| Semgrep Community Edition (`p/ci`, ERROR severity) | Whole checked-out tree |
| Gitleaks | Pull-request commit range; full branch history on scheduled and manual runs |
| OSV-Scanner | Every dependency manifest and lockfile it supports |

The check fails if any scanner fails, is skipped or cannot run. It runs on pull requests, daily on the
default branch, and by manual dispatch, with `contents: read` only. Images, actions and downloads are
pinned by digest, commit or checksum.

This repository is public, so the jobs use GitHub-hosted runners: the organization runner groups do not accept public repositories.

OSV-Scanner currently has nothing to check here because Gradle dependency locking is off and there is no lockfile.
It runs with `--allow-no-lockfiles` so that this does not fail the gate. Enable Gradle locking to get dependency coverage.

## Findings and suppressions

- Rotate any real secret first, then remove it. Use `.gitleaksignore` only for one verified false-positive fingerprint at a time.
- Fix vulnerable dependencies by upgrading or removing them. Record any accepted risk in `osv-scanner.toml` with a reason and an expiry.
- Keep Semgrep suppressions to a single line with a reason.

## Branch protection

Add `Security Gate` as a required check only after a clean pull-request run has proved this repository can produce it.
