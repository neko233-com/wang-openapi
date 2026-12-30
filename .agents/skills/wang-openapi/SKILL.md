---
name: wang-openapi
description: "Generate deterministic OpenAPI 3.1 request/response and security descriptors."
---

<!-- wang-library-agent-skill:v1 -->
# wang-openapi

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-openapi`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Source revision: `bde2e31ac6d3894c441efc4f24c8987090087562` (reviewed source, not a release tag).
- Catalog source evidence: `88186470c8f445ca5446c60fd7cf91328ad2b38f` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `OpenApi = { git = "https://github.com/neko233-com/wang-openapi", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import OpenApi;`. Do not silently update an existing lock.

## Choose the API

`NewDocument`, `NewOperation`, `NewSchemaProperty`, `NewBearerSecurity`, `Generate`

- Construct explicit path/operation and schema metadata; preserve literal route/property/status keys and validate Generate.Ok.

## Boundaries

- Flat primitive/object schemas only; auth metadata is not runtime authorization, router inference or full OpenAPI validation.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/BodySecurity.test.wang`, `tests/OpenApi.test.wang`.
- Example from repo root: `wang test tests/BodySecurity.test.wang --strict -j 1` and `wang test tests/BodySecurity.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

- Current exact canonical source strict19f CWANG=0 ownership clean and VM 10/10 actual synthetic on Mac. Historical prior platform receipts remain separate.
