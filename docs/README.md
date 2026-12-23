# GOSSO Admin documentation index

The source repository owns the **GOSSO login, account and identity administration React UI**, not the `gouno-blog` product's `/admin/*` routes. Current implementation and deployment source are `gosso-admin-frontend/src`, root Compose/Nginx files and the upstream [GOSSO backend](https://github.com/rushairer/gosso).

## Current usage and operational reference

- [Standalone bootstrap](BOOTSTRAP.md), [operations](OPERATIONS.md) and [production baseline](PRODUCTION_BASELINE.md).
- [Identity Cookie / session model](SESSION_SECURITY.md) — distinguish identity-domain browser cookies from the separate Blog Confidential BFF.
- [Support and LTS policy](SUPPORT.md) — community support, supported `1.x` versions, security-fix and LTS policy; no commercial SLA.
- [Compatibility and versioning](COMPATIBILITY.md) — the `1.0.x` supported release baseline and historical release combinations; new compatibility must be established with exact released artifacts.
- [Repository settings](REPOSITORY_SETTINGS.md), [loading ownership](LOADING_OWNERSHIP.md).
- [Gouno Blog/Blog Admin/GOSSO actual architecture and SVG](https://github.com/rushairer/gouno-blog/blob/main/docs/architecture/README.md).
- [Root release checklist](../RELEASE_CHECKLIST.md) and [root roadmap](../ROADMAP.md): publication and unverified operational gates must be distinguished.

## Certification and dated evidence

- [Showcase certification ledger](ui/showcase-parity-certifications.json) is an actively enforced source for specific UI ownership/version paths; automatic green tests do not replace manual-first recertification.
- [1.0 release gate matrix](quality/release-plan-1.0.md), [1.0.0 publication exception](quality/release-exception-1.0.0.md) and [1.0.0 release evidence](quality/release-evidence-1.0.0/release-evidence.md) record the 2026-12-23 maintainer delegation, final exact-SHA automated gate results, published artifacts, independent verification and the unverified manual/Staging/production statuses.
- [November 2026 release closeout audit](quality/ecosystem-release-final-2026-11.md), [November 11 publication exception](quality/release-exception-2026-11-11.md) and [November 11 independent release evidence](quality/release-evidence-2026-11-11/independent-verification.json) are immutable point-in-time records. The formal [v0.7.25 release](https://github.com/rushairer/gosso-admin/releases/tag/v0.7.25) exists; manual Showcase certification and external Staging remain unverified in the recorded publication exception.
- [Disposable local recovery evidence](quality/admin-disposable-recovery-2026-11-10.md), [its machine receipt](quality/evidence/admin-recovery-2026-11-10.json), [1.0 local production-like rehearsal](quality/1.0-local-rehearsal-2026-12-23.md) and [1.0 AI-assisted rendered review](ui/1.0-rendered-review-2026-12-23.md) retain their original limited local/AI-assisted scope; they do not constitute external Staging acceptance or maintainer human sign-off.
- [Historical Gosso v1.7.1 local patch packets](quality/proposals/) document the November 8–9 investigation and were **superseded by official Gosso v1.7.1/v1.7.2**. They are not a current patch queue and should not be re-applied to upstream main.
- Dated `quality/*` and `ui/*-RECERTIFICATION*` files preserve the outcome known at the time; consult current source, ledger and published releases for current status.

## Documentation hygiene

No second `doc/` directory. Keep one canonical location `docs/`, while preserving exact historical receipts. Do not claim code shipped, operational approval or manual review simply because a checklist or proposal changed status. Only remove truly duplicated evidence after checking Git history and inbound links.
