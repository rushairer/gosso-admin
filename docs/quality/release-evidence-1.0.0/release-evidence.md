# GOSSO Admin 1.0.0 release evidence — 2026-12-23

## Release outcome

| Dimension | Status |
|---|---|
| Release Published | **YES** — [v1.0.0](https://github.com/rushairer/gosso-admin/releases/tag/v1.0.0), tag commit `68546040ad7011b79dcddff83aca2c864f57928a` |
| Independent artifact verification | **PASS** — `gouno-doc` run [51365448556](https://github.com/rushairer/gouno-doc/actions/runs/51365448556) |
| Mandatory automated gates | **PASS** for the exact release commit |
| Manual Certification Ready | **NO** — ledger remains `needs-manual-recertification`; waived for publication only under the [2026-12-23 exception](../release-exception-1.0.0.md) |
| Staging Ready | **NO** — external Staging unverified; waived for publication only |
| Recovery Verified | **Local rehearsal only** — 14/14 disposable recovery checks; not target Staging, historical upgrade or rollback acceptance |
| Production Deployed | **YES** — deployed on 2026-12-23 under separate explicit maintainer authorization; see [Production deployment](#production-deployment) |

This receipt records publication, independent verification and production deployment. It does not turn unperformed manual, Staging or target recovery/upgrade/rollback checks into passes.

## Exact release commit and tag

- Repository: `rushairer/gosso-admin`
- Tag: `v1.0.0` (annotated, immutable release tag)
- Release commit: `68546040ad7011b79dcddff83aca2c864f57928a`
- Release: https://github.com/rushairer/gosso-admin/releases/tag/v1.0.0 (published 2026-12-23T15:11:29Z)
- Version metadata: `gosso-admin-frontend/package.json` and `package-lock.json` root version `1.0.0`
- Baseline: Gosso `v1.7.2` (OpenAPI `1.6.1`, database schema `25`), `@gosso/client` `0.9.3`, `@gouno/ui` `0.4.9`, Node.js `>=24.15 <25`

## Mandatory automated gates on the release commit

| Workflow | Run | Result |
|---|---|---|
| CI | [51364294543](https://github.com/rushairer/gosso-admin/actions/runs/51364294543) | success |
| Security | [51364294652](https://github.com/rushairer/gosso-admin/actions/runs/51364294652) | success |
| Images (main push build) | [51364294439](https://github.com/rushairer/gosso-admin/actions/runs/51364294439) | success |
| UI Browser Acceptance | [51364294374](https://github.com/rushairer/gosso-admin/actions/runs/51364294374) | success |
| Gosso Showcase Parity | [51364294685](https://github.com/rushairer/gosso-admin/actions/runs/51364294685) | success |
| Gosso Release Compatibility | [51364294346](https://github.com/rushairer/gosso-admin/actions/runs/51364294346) | success |

Security baseline in the release commit: Seed builder Go `1.27.5` with Go `1.26.12` module floor; frontend dependencies refreshed with fail-closed `npm audit`, govulncheck, CodeQL, dependency review and Trivy container scans passing. Automated Showcase parity is supporting evidence only and does not restore the manual-first certification ledger.

## Publication artifacts and independent verification

- Tag publication workflow: Images run [51364877151](https://github.com/rushairer/gosso-admin/actions/runs/51364877151) — success (three images built and signed, SPDX/CycloneDX SBOMs generated, release manifest published).
- Independent verifier: `rushairer/gouno-doc` at `c2de96e0b916ec8946ae4e4ff882d937b57f86d1`, workflow run [51365448556](https://github.com/rushairer/gouno-doc/actions/runs/51365448556) — success.
- Machine receipt: [independent-verification.json](independent-verification.json).

Released immutable image digests:

- `ghcr.io/rushairer/gosso-admin-frontend@sha256:a333cbbd18601a6451fe48dca1d2113f4cfcd2fc54ef3f0fa914072a5052e0ca`
- `ghcr.io/rushairer/gosso-admin-frontend-identity-admin@sha256:8b5394893af00884a294a126996f6d92e7e217dfa9894ffbebebe3367331075c`
- `ghcr.io/rushairer/gosso-admin-seed@sha256:ee346ff6aaae1e5080f4c86606ea57e101610657ffc782e60712d26b5e8b10b4`

Independent verification confirmed:

- All 9 GitHub Release assets match their API-recorded SHA-256 digests (`api_digest_verified: true` for every asset).
- All 3 images resolve from their version tag to the recorded digest (`tag_resolves_to_digest: true`).
- All 3 images have valid Cosign signatures with identity `https://github.com/rushairer/gosso-admin/.github/workflows/images.yml@refs/tags/v1.0.0` (`cosign_verified: true`).
- All 3 images publish both CycloneDX and SPDX SBOMs, and per-platform amd64/arm64 provenance records declare source SHA `68546040ad7011b79dcddff83aca2c864f57928a`.
- The receipt explicitly retains `manual_certification: not verified`, `staging: not verified` and `production_deployed: false`.

## Supporting 1.0 evidence

- AI-assisted rendered review: [docs/ui/1.0-rendered-review-2026-12-23.md](../../ui/1.0-rendered-review-2026-12-23.md) — Product browser acceptance 150/150, paired Showcase parity 32/32, 211 retained evidence files; AI-assisted only, not maintainer human sign-off.
- Local production-like rehearsal: [docs/quality/1.0-local-rehearsal-2026-12-23.md](../1.0-local-rehearsal-2026-12-23.md) — disposable PostgreSQL recovery 14/14 checks, production preflight exit 0 (1 expected warning), production Compose config exit 0, disposable local stack smoke (unauthenticated, authenticated and mutating) exit 0.
- Both supporting runs executed against candidate `0cd5d6cdd8c538de3dcc67b5c4b8665caa0098ea`; the final release commit differs from that candidate only by documentation evidence and version metadata.

## Production deployment

On 2026-12-23, after publication and independent verification, the maintainer separately authorized production host access and deployment. GOSSO Admin was updated to the released `v1.0.0` frontend and seed images pinned by immutable digest; the co-deployed Gosso and Gouno Blog components were pinned to the immutable digests of the post-release builds already running in production rather than downgraded to older release tags. Configuration and database backups were taken before the update, the admin seed completed idempotently against the existing admin account, and public blog/SSO/OIDC entry points, the admin console asset, and preserved private AI reverse-proxy routes were verified after deployment. Operational host details, exact deployment commands and backups are retained in private operator notes, not in this public repository.

## Retained limits

- Manual-first Showcase certification remains `needs-manual-recertification`; no human reviewer sign-off is claimed.
- External Staging preflight, smoke and operator acceptance remain unverified.
- Target backup/restore, historical upgrade and rollback acceptance remain unverified; local recovery evidence has a limited disposable scope only.
- Automated green results and AI-assisted rendered review do not replace manual certification or Staging acceptance.
