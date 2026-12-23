# Compatibility and Versioning

GOSSO Admin follows Semantic Versioning for the `1.x` line. Breaking changes to public contracts require a new major release; backward-compatible additions are minor releases; backward-compatible fixes are patch releases. Historical `0.x` releases may have included breaking changes, which are documented in `CHANGELOG.md` with migration guidance.

| Admin line | Gosso release | Gosso API | Database schema | `@gosso/client` | `@gouno/ui` | Status |
|---|---|---|---|---|---|---|
| `1.0.x` | `1.7.2` | OpenAPI `1.6.1` | `25` | `0.9.3` | `0.4.9` | Current supported release baseline |
| `0.1.x` | `1.1.x` | OpenAPI `1.2.x` | `20` | `0.1.x` | `—` | Historical tested combination |
| `0.3.0` | `1.2.1` | OpenAPI `1.2.x` | `20` | `0.4.0` | `—` | Historical tested combination |
| `0.4.0` | `1.2.1` | OpenAPI `1.2.x` | `20` | `0.6.0` | `—` | Historical tested combination |

**The `1.0.x` row is the current supported release baseline; historical rows are point-in-time records, not current certification.** Compatibility must be established with the exact released artifacts: the exact Admin release, the exact Gosso release image digest, the matching OpenAPI version and database schema, and the exact `@gosso/client` and `@gouno/ui` versions pinned in `gosso-admin-frontend/package.json` and its lockfile. A version range or floating image tag is not a compatibility guarantee. See [the integrated As-Is architecture](https://github.com/rushairer/gouno-blog/blob/main/docs/architecture/README.md).

The `1.0.x` baseline targets Gosso `v1.7.2` (OpenAPI `1.6.1`, database schema `25`, migrations through `0025_login_background_base64_limit`) and Node.js `>=24.15 <25`. Compatibility with another Gosso version, OpenAPI revision or schema level must be established with exact released artifacts and integration evidence before being called supported. Exact `v1.0.0` image digests and independent verification receipts are recorded in [release evidence](quality/release-evidence-1.0.0/release-evidence.md).

For the **historical 0.1.x baseline**, Gosso `1.1.0` is the minimum supported server release. It includes the role-cache migration required for a newly issued admin access token to contain the permissions used by the Admin API; earlier server builds can return `403` until a token refresh.

The legacy Seeder validates the tables and columns it writes instead of pinning a migration number. Additive migrations therefore do not block bootstrap; a missing or renamed required capability fails with an explicit error.

Image tags are discovery aids, not deployment identifiers. Production manifests must use `image@sha256:digest`, and the Admin, Gosso, and Seeder digests must come from one tested release set.

## Public contracts

Public contracts include HTTP APIs, OpenAPI schemas, environment variables, Compose/Helm values, image behavior, bootstrap behavior, and browser session storage. For the `1.x` line, additive compatible changes are minor releases and incompatible changes require a major release. Any deviation must be explicitly documented in `CHANGELOG.md` with migration guidance.
