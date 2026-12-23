# Support Policy

This document defines the support, security-fix and long-term-support policy for GOSSO Admin, effective with the `1.0.0` release (2026-12-23). The security reporting process is defined in [SECURITY.md](../SECURITY.md).

## Community support

GOSSO Admin is a single-maintainer open-source project. Community support is provided on a best-effort basis through:

- **GitHub Issues** for reproducible bugs, documentation errors and release regressions.
- **GitHub Discussions** (when enabled) for usage questions, deployment questions and design proposals.

When reporting a problem, include the Admin version, exact image digests, deployment mode, browser version, sanitized logs and reproduction steps. Never include secrets, production credentials, identity records, access tokens or private keys.

There is **no commercial support SLA** and no paid support tier. Response targets in [SECURITY.md](../SECURITY.md) are best-effort community goals, not contractual commitments.

## Supported versions

| Version line | Support status | Scope |
|---|---|---|
| Latest released `1.x` minor (including its latest patch) | **Supported** | Security fixes and critical bug fixes |
| Immediately previous `1.x` minor, for 90 days after a newer minor is released | **Best-effort security only** | Critical security fixes when feasible |
| Older `1.x` minors and all `0.x` releases | **Unsupported** | No fixes guaranteed; upgrade to a supported line |

For the `1.0.0` baseline, `1.0.x` is the supported line. When a newer `1.x` minor is published, the previous minor remains eligible for critical security fixes for 90 days on a best-effort basis and then moves to unsupported. Upgrade paths, schema changes and compatibility baselines are documented in [COMPATIBILITY.md](COMPATIBILITY.md) and [CHANGELOG.md](../CHANGELOG.md).

The supported `1.0.x` release baseline is published as `v1.0.0` and targets Gosso `v1.7.2` (OpenAPI `1.6.1`, database schema `25`), `@gosso/client` `0.9.3`, `@gouno/ui` `0.4.9`, and Node.js `>=24.15 <25`. Compatibility must be established with the exact released artifacts and lockfile; see [COMPATIBILITY.md](COMPATIBILITY.md).

## Security fixes

Security vulnerabilities must be reported privately using the process in [SECURITY.md](../SECURITY.md); do not open a public issue for a vulnerability.

- Security fixes are released as patch versions on a supported line.
- Advisories and release notes are published through GitHub Security Advisories and [CHANGELOG.md](../CHANGELOG.md) after a fix is available.
- Backports to an older minor line are best-effort, time-limited and announced only when actually released. A version number in a document is not a guarantee that a backport will be produced.
- The maintainer aims to acknowledge reports within 3 business days and provide an initial assessment within 7 business days, as stated in [SECURITY.md](../SECURITY.md). These targets are not a commercial SLA.

## LTS policy

GOSSO Admin does **not** currently offer a separately maintained commercial LTS branch. Because this is a single-maintainer open-source project, the latest released `1.x` minor line is the effective maintenance line.

The maintainer may designate a specific release as LTS only by explicitly publishing the version, support duration, included fixes and backport scope in this document and in the release notes. Until such an announcement exists, no version other than the supported `1.x` line has an LTS commitment, and no parallel long-term branch is promised.

## Scope and exclusions

Support covers the documented Admin console, first-run seeder, standalone Nginx gateway, Compose baseline and documented operational scripts for a supported release line. Support does not include:

- Production operation, incident response or managed hosting.
- Custom forks, local patches or unsupported Gosso/OpenAPI/schema combinations.
- Third-party identity providers, mail providers or infrastructure.
- Features listed as outside the verified release scope (for example SAML, SCIM, LDAP/AD or conditional access unless a future release explicitly ships and documents them).

The project is licensed under Apache-2.0; support is provided under the terms of that license and without warranty.
