# Gym OS — Development Baseline and Handoff

Prepared: 30 December 2026

## Purpose

This document records the proposed starting point for the isolated Gym OS development repository. It is based on the uploaded `saas_gym-main.zip`. Application source files in the prepared local package were copied without code edits. The package also includes an inconsistency register and a SHA-256 source manifest.

## Source identity and integrity

- Uploaded archive: `saas_gym-main.zip`
- Archive size: 2,624,006 bytes
- Archive SHA-256: `dc7c1c38ff6d8dbb59665600d33fa5e4731db33afc74f5bae59f2dd962aab2da`
- ZIP integrity test: passed
- Extracted project files: 1,042
- `.git` metadata: absent; this is a source snapshot, not a Git clone.
- The snapshot cannot independently prove which Git commit it came from. The remote `main` branch was previously read at `74bfd81256ff734b4cdd8ac4835a1f57e083d250`; do not assume byte-for-byte equivalence without a tree comparison.

## Inventory

- 27 Django app packages under `apps/`
- 568 Python files
- 288 HTML templates
- 18 JavaScript files and 3 CSS files
- 181 migration files
- 103 test modules under `tests/`
- 1,614 AST-counted `test_*` functions across the project (1,612 under `tests/`)

## Architecture observed

- Modular Django 5.2 application with PostgreSQL 16 as the CI/database target.
- Business operations are generally separated into service modules.
- Tenant isolation combines application-level gym scoping with PostgreSQL row-level security under a restricted database role.
- Financial and audit records use append-only/reversal patterns and database protections.
- CI uses Python 3.13 and PostgreSQL 16.
- `docker-compose.yml` provisions PostgreSQL only, not the full application stack.

## Product rules to preserve

- Basic: 75,000 RWF/month, up to 100 members, one branch.
- Standard: 100,000 RWF/month, up to 200 members, multiple branches.
- Premium: 150,000 RWF/month, unlimited members, multiple branches.
- 30-day Premium trial; annual price equals ten monthly payments.
- Expired unpaid gyms retain member-facing essentials; owner/staff tools are restricted and data is not deleted.
- Financial history must not be silently rewritten; use reversals with reasons.
- Demo/sample people, phone numbers, visits and amounts remain invented. No live customer counts or testimonials.
- Do not claim integrations are live merely because adapters, UI or tests exist. Distinguish implemented, unit-tested, sandbox-configured, end-to-end verified and commercially live.
- The original `saas_gym` repository and deployed application remain untouched.

## Verification evidence and limitations

- ZIP integrity passed.
- `python -m compileall -q .` passed in the prior audit workspace.
- Static AST parsing covered 568 Python files without syntax errors.
- The full Django/PostgreSQL runtime suite was not run locally because Django, psycopg and PostgreSQL 16 were unavailable.
- The previously inspected GitHub Actions run for commit `74bfd81256ff734b4cdd8ac4835a1f57e083d250` had 1,900 passing and 2 failing tests: a missing successful sign-in event and a flawed one-byte ciphertext assertion. Both need correction and a complete rerun.

## High-priority review items

See `docs/INCONSISTENCY_REGISTER.md` for the detailed register. The leading issues include mobile-money provider URL allowlisting, duplicate payment-prompt race, callback polling abuse, plaintext TOTP seeds, platform MFA enforcement, massage booking concurrency, web-push SSRF controls, tablet lockout scope, backup restore verification, API least privilege, and privacy/child-safety governance.

## Repository workflow

1. Import the complete source snapshot and verify it against the manifest.
2. Establish CI on the new repository and require a passing run before accepting the baseline.
3. Work in isolated feature branches and preserve the original repository and production deployment.
4. Do not deploy or modify production without explicit approval.

## Source manifest

`SOURCE_MANIFEST.sha256` contains SHA-256 hashes for the 1,042 files in the original extracted source snapshot. Verify the imported tree against it before modifying application code.
