# GOSSO Admin 1.0 release plan and gate matrix — 2026-12-23

This document tracks the `1.0.0` release baseline. It records what has been verified, what remains pending, and which gates are waived for publication only under the maintainer delegation. Unperformed checks are never marked passed, and no evidence is fabricated.

## Maintainer delegation

On **2026-12-23**, the maintainer delegated the release work with this instruction:

> 我现在把所有事宜全权委托给你了，如何利用Orca的特性发挥最大能力你来决定和推进。我只要一个结果：1.0发版。

This is a publication/authorization exception, **not evidence that manual certification, external Staging, recovery or production checks passed**. Its scope is recorded in [release-exception-1.0.0.md](release-exception-1.0.0.md).

## Verified baseline facts (2026-12-23)

- Previous formal release: `v0.7.25`. Target release: `1.0.0`.
- Gosso server baseline: `v1.7.2`; its `docs/openapi.yaml` at tag `v1.7.2` declares OpenAPI `1.6.1`, and its migrations include `0025_login_background_base64_limit` (database schema `25`).
- Frontend exact dependencies in `gosso-admin-frontend/package.json`: `@gosso/client` `0.9.3`, `@gouno/ui` `0.4.9`; Node.js `>=24.15 <25`.
- `1.0.0` security baseline: Seed builder Go `1.27.5` and module floor Go `1.26.12`, with refreshed frontend dependencies and npm audit required to pass (landing in the parallel security change; final evidence is recorded by the release gates).
- `docs/ui/showcase-parity-certifications.json` remains `needs-manual-recertification`.

## Gate matrix

| Gate | Status | Evidence | Owner-or-remaining-action |
|---|---|---|---|
| Automated CI (format, lint, typecheck, unit/coverage tests, build, Seed Go tests/vet) | **Pending — mandatory** | No final `1.0.0` release-commit run recorded yet. Historical `v0.7.25` receipts are not current evidence. | Release owner: run and record exact-SHA CI results after the security change and coordinator version bump land. |
| Security, dependency and container scans (fail-closed npm audit, govulncheck, CodeQL, dependency review, image scans) | **Pending — mandatory** | 1.0 security baseline is Go `1.27.5` builder / Go `1.26.12` module floor with refreshed frontend dependencies. Final exact-SHA scan evidence is to be recorded. | Coordinator: confirm the parallel security change is merged, then record final exact-SHA Security/Images runs. |
| Browser acceptance | **Pending — mandatory** | Historical `v0.7.25` browser receipts are not `1.0.0` evidence. | Release owner: record final exact-SHA Browser Acceptance run. |
| Automated Showcase parity | **Pending — mandatory** | Automated parity is supporting evidence only; the ledger remains `needs-manual-recertification`. | Release owner: record final exact-SHA parity run. |
| Released-Gosso compatibility | **Pending — mandatory** | Target baseline: Gosso `v1.7.2` (OpenAPI `1.6.1`, schema `25`, signed image digest referenced in `.env.production.example`). Final `1.0.0` run not yet recorded. | Release owner: record final exact-SHA compatibility run against the exact signed Gosso `v1.7.2` digest. |
| Image publication, signatures, SBOMs, provenance and independent artifact verification | **Pending — mandatory** | No `1.0.0` tag, images or release artifacts exist yet. | Coordinator: tag/publish after merge, then record and independently verify exact digests, Cosign identity, SBOMs and provenance. |
| Manual-first Showcase certification | **Pending / exception** — ledger `needs-manual-recertification`; not performed; waived for publication only | [Showcase certification ledger](../ui/showcase-parity-certifications.json) and [recertification record](../ui/GOSSO_ADMIN_ECOSYSTEM_ALIGN_RECERTIFICATION_2026_11_03.md). No reviewer or direct human rendered review is claimed. | Maintainer: direct rendered review and separate sign-off remain outstanding; not required for `1.0.0` publication under the exception. |
| External Staging acceptance | **Unverified / exception** — waived for publication only | No authorized Staging target, preflight, smoke or operator receipt exists for `1.0.0`. Historical [disposable local recovery](admin-disposable-recovery-2026-11-10.md) has a limited local scope only. | Maintainer/operator: provide an authorized target and receipts; not required for `1.0.0` publication under the exception. |
| Target backup/restore/upgrade/rollback | **Unverified / exception** — waived for publication only | No target backup/restore, upgrade or rollback receipt exists for `1.0.0`. | Maintainer/operator: rehearse and record on an authorized target; not required for `1.0.0` publication under the exception. |
| Production deployment | **Not authorized / not performed** | No production authorization or deployment receipt exists. | Requires separate explicit production authorization; outside this release. |
| Compatibility baseline documentation | **Documented** | [COMPATIBILITY.md](../COMPATIBILITY.md): `1.0.x` row with Gosso `1.7.2`, OpenAPI `1.6.1`, schema `25`, `@gosso/client` `0.9.3`, `@gouno/ui` `0.4.9`. | Release owner: confirm final lockfile and exact released image digests remain aligned. |
| Support and LTS policy | **Documented** | [docs/SUPPORT.md](../SUPPORT.md) and [SECURITY.md](../../SECURITY.md): community support, supported `1.x` window, security-fix policy, no commercial SLA and no separately maintained commercial LTS branch. | Maintainer: keep policy current as releases ship. |

## Completion terminology

`Release Published` is separate from `Manual Certification Ready`, `Staging Ready`, `Recovery Verified` and `Production Deployed`. Publication under the maintainer exception does not change those statuses. Final automated checks remain mandatory and must be recorded for the exact release commit.
