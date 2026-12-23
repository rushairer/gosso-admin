# GOSSO Admin Console

GOSSO Admin Console is a self-hosted identity administration client for the `gosso` OpenID Connect / OAuth 2.0 provider. This repository owns the React admin console, a first-run seeder, local compose wiring, and an Nginx same-origin gateway. The Gosso server is consumed as a versioned container image instead of a source submodule.

The `1.0.0` release baseline is a professional, testable release baseline: local users can try it quickly, operators get clear production guardrails, and contributors can verify the critical authentication and administration paths.

## What Is Included

- Admin console: OAuth2 clients, user accounts, role assignment, account lockout clearing, MFA reset, consent revocation, audit log search, and system status.
- First-run seeder: local admin user and admin-console OAuth client bootstrap.
- Local stack wiring: PostgreSQL, Redis, Mailpit, Gosso image, admin frontend, and same-origin gateway.
- Operations: preflight checks, smoke checks, Dockerfile for the admin frontend, and Dockerfile for the seeder.

For current/archived document ownership, see [the documentation index](docs/README.md). The current formal release is [v1.0.0](https://github.com/rushairer/gosso-admin/releases/tag/v1.0.0); the previous formal release is [v0.7.25](https://github.com/rushairer/gosso-admin/releases/tag/v0.7.25). `v1.0.0` targets Gosso `v1.7.2` (OpenAPI `1.6.1`, schema `25`), `@gosso/client` `0.9.3` and `@gouno/ui` `0.4.9`; it was published under the [2026-12-23 maintainer exception](docs/quality/release-exception-1.0.0.md) after mandatory automated gates passed and independent artifact verification succeeded ([release evidence](docs/quality/release-evidence-1.0.0/release-evidence.md)). Manual Showcase certification and external Staging acceptance remain unverified; production deployment was performed on 2026-12-23 under separate maintainer authorization and recorded in the [release evidence](docs/quality/release-evidence-1.0.0/release-evidence.md).

## Architecture

In the integrated Blog/SSO cluster, **Blog Admin is not this application**: it is `gouno-blog/blog-frontend`'s `/admin/*` route. This repository builds the **GOSSO identity UI** (login, account self-service, SSO administration). The distinct Blog Go backend embeds the Confidential BFF; it obtains OIDC tokens server-to-server. See the [source-verified integrated architecture](https://github.com/rushairer/gouno-blog/blob/main/docs/architecture/README.md).

The diagram below describes this repository's **standalone Nginx gateway** topology; the integrated Blog production Compose instead uses Caddy with independent `blog.<domain>` and `sso.<domain>` origins. Do not mistake these for identical deployments.


```text
Browser
  |
  v
Nginx Gateway :8080
  |-- /                         -> gosso-admin-frontend
  |-- /api/v1/*                 -> gosso
  |-- /oauth2/* /oidc/*         -> gosso
  |-- /.well-known/* /swagger/* -> gosso

gosso image -> PostgreSQL + Redis
seed  -> PostgreSQL first-run bootstrap
```

The gateway keeps the SPA and identity APIs on the same origin, which avoids local CORS and third-party cookie surprises during OIDC redirects.

When embedding this console into a larger same-origin business cluster, build the frontend with `VITE_APP_BASE_PATH=/identity-admin` and route `/identity-admin/*` to `gosso-admin-frontend`. Standalone deployments can keep the default root path.

## Local Quick Start

1. Generate a local RSA signing key:

   ```bash
   mkdir -p keys
   openssl genpkey -algorithm RSA -out keys/private.pem -pkeyopt rsa_keygen_bits:2048
   chmod 600 keys/private.pem
   ```

2. Run a local preflight:

   ```bash
   ./scripts/preflight.sh development
   ```

   Warnings about local defaults are expected in development.

3. Start the stack:

   ```bash
   docker compose up -d
   ```

4. Open [http://localhost:8080](http://localhost:8080).

Local development seeds an administrator account by default:

- Username: `admin`
- Password: `admin123`

These credentials are for local development only. Change `ADMIN_USERNAME` and `ADMIN_PASSWORD` in `docker-compose.yml` for any shared demo, staging, or production-like environment.

The local stack uses published images by default:

- `ghcr.io/rushairer/gosso:${GOSSO_IMAGE_TAG:-main}`
- `ghcr.io/rushairer/gosso-admin-frontend:${GOSSO_ADMIN_FRONTEND_IMAGE_TAG:-main}`
- `ghcr.io/rushairer/gosso-admin-seed:${GOSSO_ADMIN_SEED_IMAGE_TAG:-main}`

Pin these tags to immutable `sha-...` tags or digests for repeatable staging and production deployments. To build the admin frontend and seed from the current checkout, run:

```bash
docker compose -f docker-compose.yml -f docker-compose.source.yml up -d --build
```

## First Verification

After startup, run:

```bash
./scripts/smoke.sh
```

To include authenticated admin API checks:

```bash
ADMIN_PASSWORD=admin123 ./scripts/smoke.sh
```

Expected unauthenticated checks include `/readiness`, `/.well-known/openid-configuration`, `/.well-known/jwks.json`, and `/swagger`. Authenticated checks verify admin login, account listing, and audit log listing.

To also create and clean up a temporary OAuth2 client and user account, run against a disposable local or staging environment:

```bash
ADMIN_PASSWORD=admin123 SMOKE_MUTATE=true ./scripts/smoke.sh
```

If your admin APIs require an access token minted through the admin SPA OIDC flow, pass `SMOKE_ACCESS_TOKEN` instead of `ADMIN_PASSWORD`.

## Production Baseline

Before using this stack outside your laptop:

1. Use HTTPS and set `GOUNO_AUTH_ISSUER` to the public HTTPS issuer.
2. Replace every default secret: admin password, PostgreSQL password, Redis password, TOTP encryption key, verification hash pepper, OAuth provider secrets, SMTP password.
3. Use a real SMTP service with `GOUNO_SMTP_TLS_POLICY=mandatory`.
4. Set explicit CORS origins and trusted proxy CIDRs.
5. Keep the RSA private key outside Git, set file mode `600`, and plan key rotation.
6. Run:

   ```bash
   ./scripts/preflight.sh production
   docker compose config
   ```

See [docs/PRODUCTION_BASELINE.md](docs/PRODUCTION_BASELINE.md) and [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) for the release gate.

For a hardened deployment, start from `docker-compose.production.yml` and `.env.production.example`. Every image is required to use an immutable digest; databases are not published to the host, and the legacy Seeder is available only through the one-time `bootstrap` profile. See [production operations](docs/OPERATIONS.md), [compatibility](docs/COMPATIBILITY.md), and [bootstrap](docs/BOOTSTRAP.md).

## Development

Frontend build and CI use Node.js 24 LTS (Node >=24.15 and <25). Use the same Node 24 major for local npm commands and Docker builds.

Frontend:

```bash
cd gosso-admin-frontend
npm ci
npm run dev
```

The frontend consumes the exact registry-published `@gosso/client` version from `gosso-admin-frontend/package.json` and its integrity-pinned lockfile. Do not duplicate a historical version number here; CI uses `npm ci`. OAuth/OIDC,
PKCE, session refresh, identity CSRF, MFA, passkey, profile, session, and
password-reset protocol logic belongs to the SDK; React pages only manage UI
state and call SDK methods.

The login screen is the GOSSO-hosted authentication UI. Standalone deployments
serve it at `/login`; shared-gateway deployments set `GOUNO_AUTH_LOGIN_URL` to
the console base path (for example `/identity-admin/login`). Business SPAs must
redirect to the issuer's authorization endpoint and must not duplicate the
username/password, MFA, or passkey forms.

Set `VITE_SHOW_DEV_CREDENTIALS=true` only when you intentionally want the local login screen to show seeded development credentials.
Set `VITE_APP_BASE_PATH=/identity-admin` when testing the console behind a shared gateway sub-path.

Useful root-level checks:

```bash
./scripts/preflight.sh development
docker compose config
./scripts/smoke.sh
```

## API Documentation

Swagger is served in local/debug deployments at [http://localhost:8080/swagger](http://localhost:8080/swagger). The OpenAPI source is maintained by the `gosso` server repository and should match the deployed Gosso image tag.

For production, keep Swagger behind administrative network controls or disable it at the gateway.

## Security Notes

- The seeder refuses to use `admin123` in production-like environments.
- The preflight script fails production-like environments for weak/default secrets and unsafe issuer/SMTP/database settings.
- `/readiness` checks PostgreSQL and Redis only. SMTP failures appear when email is actually sent.
- Redis stores sessions, rate-limit state, and revocation/blacklist data. Treat Redis persistence and restore age as security-sensitive.

## Release Status

This is an actively maintained identity administration frontend. The published `v1.0.0` release targets Gosso `v1.7.2`, `@gosso/client` `0.9.3` and `@gouno/ui` `0.4.9`, with the Go `1.27.5` builder / Go `1.26.12` module-floor security baseline for Seed and refreshed frontend dependencies. See [CHANGELOG.md](CHANGELOG.md), [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md), [docs/SUPPORT.md](docs/SUPPORT.md) and [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md).

`v1.0.0` was published under an explicit maintainer publication exception recorded in [docs/quality/release-exception-1.0.0.md](docs/quality/release-exception-1.0.0.md) after mandatory automated gates passed and independent artifact verification succeeded; exact runs, image digests and receipts are recorded in [docs/quality/release-evidence-1.0.0/release-evidence.md](docs/quality/release-evidence-1.0.0/release-evidence.md). Remaining gates are tracked in [docs/quality/release-plan-1.0.md](docs/quality/release-plan-1.0.md): manual-first Showcase certification remains `needs-manual-recertification` and unverified; external Staging, backup/restore, upgrade/rollback remain unverified; production deployment was performed on 2026-12-23 under separate maintainer authorization and is recorded in the [release evidence](docs/quality/release-evidence-1.0.0/release-evidence.md). Automated green results do not replace manual certification or Staging acceptance. SAML, SCIM, LDAP/AD and conditional access are outside the verified functionality of this documentation snapshot.

## Community and license

GOSSO Admin is licensed under Apache-2.0. Please read [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [SUPPORT.md](docs/SUPPORT.md), and [ROADMAP.md](ROADMAP.md) before contributing or reporting a problem.
