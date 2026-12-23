# GOSSO Admin 1.0.0 maintainer-directed publication exception — 2026-12-23

## Authorization and scope

On 2026-12-23, the maintainer delegated the `1.0.0` release work with this instruction:

> 我现在把所有事宜全权委托给你了，如何利用Orca的特性发挥最大能力你来决定和推进。我只要一个结果：1.0发版。

This authorizes proceeding with the `1.0.0` release publication and its documentation, and accepts the outstanding manual and Staging risk for this release only. It is an explicit publication/authorization exception, **not evidence that an unperformed check passed**.

## Scope

- **Publication authorization:** release documentation, compatibility/support metadata, version bump, tag, publication workflow and release artifacts for `1.0.0` may proceed under this delegation after mandatory automated gates pass.
- **Automated gates remain mandatory:** CI, security/dependency/image scans, browser acceptance, automated Showcase parity and released-Gosso compatibility must pass for the final release commit. Failed scans, signatures or publication workflows are not waived and must not be hidden.
- **Manual-first Showcase human certification is waived for publication only.** The certification ledger remains `needs-manual-recertification`. No reviewer, direct human rendered review or certification is fabricated.
- **External Staging and target recovery/upgrade/rollback are waived for publication only.** Target Staging preflight/smoke, backup/restore, upgrade and rollback acceptance remain unperformed and unverified. Existing isolated local recovery evidence retains its original limited scope and does not fill the Staging gate.
- **Production deployment requires separate explicit authorization.** Such authorization was provided separately by the maintainer on 2026-12-23; the deployment is recorded below.
- Existing checklist rows for unperformed work remain unchecked. This exception does not change runtime security controls, tests, thresholds, certification policy or repository rules.
- Any independent approval absent from the release metadata PR is part of the requested publication exception; GitHub-enforced rules remain intact.

## Verified baseline facts

- Target release: `1.0.0`; previous formal release: `v0.7.25`.
- Gosso baseline: `v1.7.2`, OpenAPI `1.6.1` (verified from `docs/openapi.yaml` at tag `v1.7.2`), database schema `25` (migrations through `0025_login_background_base64_limit`).
- Frontend exact dependencies: `@gosso/client` `0.9.3`, `@gouno/ui` `0.4.9`; Node.js `>=24.15 <25`.
- Security baseline for `1.0.0`: Seed builder Go `1.27.5`, module floor Go `1.26.12`, refreshed frontend dependencies with npm audit passing. Exact final lockfile, workflow, image digest and independent verification evidence is recorded in [release evidence](release-evidence-1.0.0/release-evidence.md).

## Status retained honestly

- **Release publication:** `v1.0.0` published on 2026-12-23 at release commit `68546040ad7011b79dcddff83aca2c864f57928a`; exact-SHA automated gates passed and independent artifact verification succeeded — see [release evidence](release-evidence-1.0.0/release-evidence.md).
- **Manual-first Showcase certification:** not performed; ledger remains `needs-manual-recertification`; waived for publication only.
- **External Staging, target backup/restore, upgrade/rollback:** unverified; waived for publication only.
- **Production deployment:** performed on 2026-12-23 under separate explicit maintainer authorization (see addendum); this does not alter manual or Staging statuses.
- **Support/LTS policy:** documented in [docs/SUPPORT.md](../SUPPORT.md) and [SECURITY.md](../../SECURITY.md); no commercial SLA and no separately maintained commercial LTS branch.

## Completion terminology

Publication proceeded under this exception after the final automated checks and independent artifact verification. `Release Published` is separate from `Manual Certification Ready`, `Staging Ready`, `Recovery Verified` and `Production Deployed`. Full original release-train quality closure remains incomplete until those actual receipts exist.

## 2026-12-23 production deployment addendum

After publication and independent verification, the maintainer separately authorized production host access and operation. GOSSO Admin `v1.0.0` frontend and seed images were deployed with immutable digest pins; co-deployed Gosso and Gouno Blog images were pinned to the immutable digests of the post-release builds already running in production rather than downgraded. Pre-deployment configuration and database backups were retained, and the admin console, SSO/OIDC endpoints, blog and preserved private AI routes were verified. Host details and operational commands remain in private operator notes. Manual-first Showcase certification and external Staging/target recovery acceptance remain unverified.
