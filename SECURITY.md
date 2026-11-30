# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| `main` | Yes |

## Reporting a Vulnerability

Report vulnerabilities privately to **calebfbyker@gmail.com** with the subject line `[SECURITY] codeximmortalmaster`.

- Please include reproduction steps, affected files, and impact assessment.
- Do not open public issues for suspected vulnerabilities.
- You will receive an acknowledgment within 72 hours.

## Security Posture

This section describes intent and what was checked. It is not a certification or audit.

- **Secrets:** Real credentials are not intended to be stored in version control. Committed `*.env` files hold blank or non-production placeholder values only (for example, `dev.env` and `staging.env` contain placeholder database passwords for local use; `production.env` and `airgap.env` leave secrets blank). Runtime secrets are intended to be injected via HashiCorp Vault. As of 2026-11-30 the current env files were reviewed by hand; the full git history has not been scanned.
- **Cryptography:** Post-quantum algorithms (ML-KEM, ML-DSA per FIPS 203/204) are configured with environment-tiered parameter sets. Test coverage and independent review are pending, and key rotation is a planned control, not a verified one.
- **Human gates:** High-impact operations (master shard rotation, doctrine changes, registry renumbering, kinetic/space/OT domains, and funding decisions) are designed to require explicit human approval.
- **Scope:** This project is a defensive, governance, and simulation platform. It does not provide operational uplift for weapons or offensive attacks on real systems.

## Licensing Note

As of 2026-11-30 this repository's license is changing from Apache-2.0 to a proprietary view-only notice going forward. Earlier versions remain available under Apache-2.0. See `LICENSE`.
