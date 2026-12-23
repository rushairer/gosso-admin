# GOSSO Admin 1.0 release plan and gate matrix — 2026-12-23

This document tracks the `1.0.0` release baseline. It records what has been verified, what remains pending, and which gates are waived for publication only under the maintainer delegation. Unperformed checks are never marked passed, and no evidence is fabricated.

## Maintainer delegation

On **2026-12-23**, the maintainer delegated the release work with this instruction:

> 我现在把所有事宜全权委托给你了，如何利用Orca的特性发挥最大能力你来决定和推进。我只要一个结果：1.0发版。

This is a publication/authorization exception, **not evidence that manual certification, external Staging, recovery or production checks passed**. Its scope is recorded in [release-exception-1.0.0.md](release-exception-1.0.0.md).

## Verified baseline facts (2026-12-23)

- Previous formal release: `v0.7.25`. Published release: `v1.0.0` at commit `68546040ad7011b79dcddff83aca2c864f57928a`.
- Gosso server baseline: `v1.7.2`; its `docs/openapi.yaml` at tag `v1.7.2` declares OpenAPI `1.6.1`, and its migrations include `0025_login_background_base64_limit` (database schema `25`).
- Frontend exact dependencies in `gosso-admin-frontend/package.json`: `@gosso/client` `0.9.3`, `@gouno/ui` `0.4.9`; Node.js `>=24.15 <25`.
- `1.0.0` security baseline: Seed builder Go `1.27.5` and module floor Go `1.26.12`, with refreshed frontend dependencies and npm audit passing (merged in #109; final exact-SHA evidence is recorded in [release evidence](release-evidence-1.0.0/release-evidence.md)).
- `docs/ui/showcase-parity-certifications.json` remains `needs-manual-recertification`.

## Gate matrix

| Gate | Status | Evidence | Owner-or-remaining-action |
|---|---|---|---|
| Automated CI (format, lint, typecheck, unit/coverage tests, build, Seed Go tests/vet) | **Passed** | [CI run 51364294543](https://github.com/rushairer/gosso-admin/actions/runs/51364294543) on release commit `6854604`. | Complete — see [release evidence](release-evidence-1.0.0/release-evidence.md). |
| Security, dependency and container scans (fail-closed npm audit, govulncheck, CodeQL, dependency review, image scans) | **Passed** | [Security run 51364294652](https://github.com/rushairer/gosso-admin/actions/runs/51364294652) on release commit `6854604`; Go `1.27.5` builder / Go `1.26.12` module floor with refreshed frontend dependencies. | Complete — see [release evidence](release-evidence-1.0.0/release-evidence.md). |
| Browser acceptance | **Passed** | [UI Browser Acceptance run 51364294374](https://github.com/rushairer/gosso-admin/actions/runs/51364294374) on release commit `6854604`. | Complete. |
| Automated Showcase parity | **Passed** | [Gosso Showcase Parity run 51364294685](https://github.com/rushairer/gosso-admin/actions/runs/51364294685) on release commit `6854604`; automated parity is supporting evidence only and the ledger remains `needs-manual-recertification`. | Complete for the automated gate. |
| Released-Gosso compatibility | **Passed** | [Gosso Release Compatibility run 51364294346](https://github.com/rushairer/gosso-admin/actions/runs/51364294346) on release commit `6854604` against the signed Gosso `v1.7.2` baseline (OpenAPI `1.6.1`, schema `25`). | Complete. |
| Image publication, signatures, SBOMs, provenance and independent artifact verification | **Published and independently verified** | Tag `v1.0.0` at `6854604`; [Images tag run 51364877151](https://github.com/rushairer/gosso-admin/actions/runs/51364877151); independent verification run [51365448556](https://github.com/rushairer/gouno-doc/actions/runs/51365448556); digests and receipts in [release evidence](release-evidence-1.0.0/release-evidence.md). | Complete. |
| Manual-first Showcase certification | **Pending / exception** — ledger `needs-manual-recertification`; not performed; waived for publication only | [Showcase certification ledger](../ui/showcase-parity-certifications.json) and [recertification record](../ui/GOSSO_ADMIN_ECOSYSTEM_ALIGN_RECERTIFICATION_2026_11_03.md). No reviewer or direct human rendered review is claimed. | Maintainer: direct rendered review and separate sign-off remain outstanding; not required for `1.0.0` publication under the exception. |
| External Staging acceptance | **Unverified / exception** — waived for publication only | No authorized Staging target, preflight, smoke or operator receipt exists for `1.0.0`. Historical [disposable local recovery](admin-disposable-recovery-2026-11-10.md) has a limited local scope only. | Maintainer/operator: provide an authorized target and receipts; not required for `1.0.0` publication under the exception. |
| Target backup/restore/upgrade/rollback | **Unverified / exception** — waived for publication only | No target backup/restore, upgrade or rollback receipt exists for `1.0.0`. | Maintainer/operator: rehearse and record on an authorized target; not required for `1.0.0` publication under the exception. |
| Production deployment | **Deployed** — performed 2026-12-23 under separate explicit maintainer authorization | GOSSO Admin `v1.0.0` images deployed and verified on the production host; backups and operational details retained in private operator notes. | Monitor; rollback from pre-deployment backup if required. |
| Compatibility baseline documentation | **Documented** | [COMPATIBILITY.md](../COMPATIBILITY.md): `1.0.x` row with Gosso `1.7.2`, OpenAPI `1.6.1`, schema `25`, `@gosso/client` `0.9.3`, `@gouno/ui` `0.4.9`. | Release owner: confirm final lockfile and exact released image digests remain aligned. |
| Support and LTS policy | **Documented** | [docs/SUPPORT.md](../SUPPORT.md) and [SECURITY.md](../../SECURITY.md): community support, supported `1.x` window, security-fix policy, no commercial SLA and no separately maintained commercial LTS branch. | Maintainer: keep policy current as releases ship. |

## Completion terminology

`Release Published` is **YES** for `v1.0.0` at `6854604`, and `Production Deployed` is **YES** following the separate 2026-12-23 maintainer authorization. `Manual Certification Ready`, `Staging Ready` and target `Recovery Verified` remain unverified as recorded above. Publication and deployment do not change those statuses.
