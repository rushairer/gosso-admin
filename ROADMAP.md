# GOSSO Admin roadmap

> **Current source and release baseline (reviewed 2026-12-23):** [v1.0.0](https://github.com/rushairer/gosso-admin/releases/tag/v1.0.0) is published at commit `68546040ad7011b79dcddff83aca2c864f57928a` on top of the previous formal release [v0.7.25](https://github.com/rushairer/gosso-admin/releases/tag/v0.7.25). Mandatory automated gates passed for the exact release commit and independent artifact verification passed ([release evidence](docs/quality/release-evidence-1.0.0/release-evidence.md)). Publication proceeded under the explicit [2026-12-23 maintainer publication exception](docs/quality/release-exception-1.0.0.md). Manual-first Showcase certification and external Staging/backup/restore/upgrade/rollback acceptance remain **unverified and waived for publication only**; production deployment was performed on 2026-12-23 under separate explicit maintainer authorization and is recorded in the [release evidence](docs/quality/release-evidence-1.0.0/release-evidence.md). See [the 1.0 gate matrix](docs/quality/release-plan-1.0.md), [docs/README.md](docs/README.md) and [the integration architecture](https://github.com/rushairer/gouno-blog/blob/main/docs/architecture/README.md) for actual deployment boundaries. Existing audit/publishing receipts preserve **unverified manual Showcase certification and external Staging/production acceptance**. A future item is not a defect claim; verify code and evidence first.

## Delivered foundations (not an all-gates production certification)

- React/Vite administrative frontend using the published `@gosso/client` dependency from the lockfile, with account security and management routes. The `1.0.0` dependency baseline is `@gosso/client` `0.9.3` and `@gouno/ui` `0.4.9` on Node.js `>=24.15 <25`.
- GOSSO identity service and frontend deployed as separate containers in the integrated Blog topology; this repository also maintains a **standalone Nginx gateway** Compose option.
- Server-side GOSSO API authorization, login/MFA/Passkey/session security mechanisms, Compose security baseline, published release artifacts and smoke/CI gates. The `1.0.0` compatibility baseline is Gosso `v1.7.2` (OpenAPI `1.6.1`, database schema `25`).
- `1.0.0` security baseline: Seed builder Go `1.27.5` with Go `1.26.12` module floor, and refreshed frontend dependencies with npm audit required to pass (exact final evidence is recorded in [release evidence](docs/quality/release-evidence-1.0.0/release-evidence.md)).
- Cross-product Showcase parity fixtures and a certification ledger; `verified` is valid only under the ledger's exact version, canonical-path and manual-review conditions. The ledger remains `needs-manual-recertification`.
- Support and LTS policy published in [docs/SUPPORT.md](docs/SUPPORT.md).

## 1.0 gate summary

The complete matrix is maintained in [docs/quality/release-plan-1.0.md](docs/quality/release-plan-1.0.md).

- **Mandatory automated gates:** passed for the final release commit `6854604` (CI, security/dependency/image scans, browser acceptance, automated Showcase parity, released-Gosso compatibility, publication and independent artifact verification); exact-SHA evidence is recorded in [release evidence](docs/quality/release-evidence-1.0.0/release-evidence.md).
- **Manual-first Showcase certification:** pending; ledger remains `needs-manual-recertification`. Not performed; waived for publication only under the maintainer exception.
- **External Staging and recovery/upgrade/rollback:** unverified; waived for publication only. No target Staging receipt, backup/restore, upgrade or rollback acceptance exists for `1.0.0`.
- **Production deployment:** deployed on 2026-12-23 under separate explicit maintainer authorization using the released `v1.0.0` images pinned by immutable digest; operational details and backups retained in private operator notes.
- **Support/LTS policy:** documented in [docs/SUPPORT.md](docs/SUPPORT.md) and [SECURITY.md](SECURITY.md); no commercial SLA and no separately maintained commercial LTS branch.

## Work requiring explicit fresh evidence before calling complete

- Manual-first rendered Showcase recertification and browser review for any `needs-manual-recertification` entries.
- Authorized external Staging and target backup/restore, upgrade/rollback receipts.
- Observability and audit retention SLOs, disaster-recovery RPO/RTO, scalability and accessibility (WCAG 2.2 AA): measure and document actual tested scope rather than assuming a P0/P1/P2 label implies readiness.
- Optional enterprise protocols (SCIM, LDAP/AD, SAML federation, conditional access): **future product decisions**, not features guaranteed by the current release.

## Historical milestone taxonomy (not actionable checkboxes)

- **P0 — Open-source and distribution baseline:** governance, CI, SBOM/signatures, release discipline; versioned artifacts already exist.
- **P1 — Identity security and compatibility:** active code area; only verified contracts count as completed.
- **P2 — Production operations:** platform/environment-specific acceptance and repeatable recovery evidence.
- **P3 — Enterprise integrations:** opt-in roadmap after core operational needs are established.

Roadmap entries are directional, not delivery commitments, and the P0–P3 labels are not release checkboxes. Do not turn dated local proposals into current TODOs; the original November 8–9 Gosso v1.7.1 patches were superseded by official Gosso v1.7.1/v1.7.2 releases.
