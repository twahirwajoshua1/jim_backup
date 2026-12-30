# Gym OS — Inconsistency and Risk Register

Prepared from the uploaded source snapshot and prior audit notes. Confirmed source/document mismatches are distinguished from risks that still require runtime evidence.

## A. Documentation and inventory inconsistencies

| ID | Area | Conflict | Action |
|---|---|---|---|
| D-01 | App count | README/settings refer to nine apps; source has 27 Django app packages. `apps/modules/catalog.py` separately defines 10 customer-facing product modules. | Distinguish Django packages from product modules. |
| D-02 | Feature status | README says leads/CRM, classes/bookings, inventory and mobile-money collection are not built, while source contains modules and tests. | Publish a capability matrix; code presence does not prove provider or commercial readiness. |
| D-03 | Open questions | `docs/open-questions.md` includes entries already marked DECIDED or BUILT. | Reconcile each against decision records and code; retain genuinely unresolved questions. |
| D-04 | MFA | Platform TOTP is optional unless enrolled, while decision wording implies it is decided. | Product owner must confirm mandatory enrollment; do not silently change policy. |
| D-05 | Restore cadence | Operations documentation says quarterly; restore scripts say weekly. | Define whether weekly automated checks and quarterly human drills coexist. |
| D-06 | Backup destination | Encrypted-copy tooling exists, but a second in-country destination is undecided. | Provision, monitor and restore-test a real separate destination. |
| D-07 | Deployment status | README says hosting/deployment is not done, while a test deployment is known. | Confirm topology and data classification before updating deployment claims. |
| D-08 | Test count | 1,612 tests under `tests/`; 1,614 `test_*` functions across repository. | State scope with counts. |
| D-09 | App count correction | Initial audit said 26; later inventory found 27. | Use 27. |
| D-10 | Stale comments | README and settings comments still refer to nine applications. | Correct documentation without changing runtime behavior. |

## B. Source-level security, integrity and reliability findings

These are audit findings requiring targeted confirmation and tests; they are not evidence of a production exploit.

1. **Mobile-money provider URL validation:** source accepts any HTTPS base URL while authenticated requests are sent to it. Use provider-specific hostname allowlists, URL parsing, redirect controls and egress restrictions.
2. **Mobile-money initiation race:** concurrent requests may both pass the WAITING check and issue duplicate payment prompts. Serialize per invoice and add a database invariant where practical.
3. **Callback polling abuse:** a public callback invokes a forced provider check that bypasses the ordinary polling interval. Add provider authentication where supported and a non-bypassable rate limit.
4. **TOTP seed at rest:** `SignInCode.secret` is stored as plaintext. Encrypt with a separately managed key and test rotation/recovery.
5. **Platform MFA:** staff without confirmed TOTP can use password-only sign-in; the failure counter is session-scoped. Confirm policy and implement persistent throttling.
6. **Massage booking race:** availability check and booking write are not serialized by a shared resource lock. Add locking or a PostgreSQL exclusion constraint and concurrency tests.
7. **Web-push endpoint validation:** user-supplied HTTPS endpoints are used for outbound requests. Verify library behavior and harden against SSRF, redirects and DNS rebinding.
8. **Member-card bearer tokens:** long-lived random tokens are stored raw and grant access to member portal screens. Consider keyed-hash storage, expiry/revocation and URL exposure controls.
9. **Tablet pairing lockout:** a global wrong-code throttle can affect all gyms/tablets. Scope lockout and recovery while retaining an abuse ceiling.
10. **Backup restore validation:** current restore tests check table presence/minimum counts rather than comparing a backup-time manifest. Add stronger integrity checks.
11. **Off-site backup:** no operational second location is established by source code alone.
12. **API data scope:** one API key appears to allow broad member/contact/payment/attendance access without per-key scopes or visible rate limits. Add least-privilege scopes, expiry/rotation and rate controls.
13. **Backup cleanup:** Linux backup script may leave a `.partial` dump after failure; add cleanup.
14. **Privacy and child safety:** privacy terms and under-18 community policy require legal/safeguarding review before real-user onboarding.
15. **Front-end QA:** no browser end-to-end/accessibility/responsive suite is evident in CI. Add representative browser tests.
16. **Provider/email validation:** no live MTN/Airtel sandbox, callback infrastructure or real mailbox validation was performed in this audit.

## C. CI evidence and corrections

- Previously inspected CI run: 1,900 passed, 2 failed.
- Sign-in test failure: expected a `SIGNED_IN` event but none was recorded; root cause is not established.
- One-byte ciphertext test is a probabilistic assertion; a coincidental byte in the encrypted header/salt does not establish encryption failure. Replace it with round-trip, ciphertext inequality and authenticated tamper-detection assertions.
- Branch protection status is unknown; an API read was denied. Verify in repository settings.
- ZIP has no Git metadata; archive hash does not prove equivalence to the remote commit.

## D. Product and operational constraints

- Keep sample/demo people, phone numbers, visits and money invented.
- Distinguish feature implementation from integration readiness and commercial operation.
- Preserve financial append-only/reversal behavior and tenant isolation (application scoping plus PostgreSQL RLS).
- Preserve Basic/Standard/Premium prices and entitlements unless explicitly approved.
- Keep original repository and deployment untouched.
- AI assistant remains on hold in the source decision log; do not treat it as approved merely because it appears in product ideas.
- Data residency/controller-processor questions and in-country second backup destination remain unresolved.

## E. Before production sign-off

1. Resolve or explicitly accept each high-priority security finding.
2. Fix both failing CI tests and rerun the full suite on PostgreSQL 16.
3. Run concurrency tests for mobile-money initiation and massage booking.
4. Validate RLS policies and cross-tenant adversarial cases on PostgreSQL 16.
5. Validate restore integrity, media/file backup coverage and independent off-site backup.
6. Complete privacy/child-safety review and provider sandbox testing.
7. Add browser tests for owner, receptionist, member, company and platform flows.
8. Reconcile README, `CLAUDE.md`, settings comments, open questions and decision records.
