# wang-openapi

Deterministic OpenAPI 3.1 JSON documents from explicit Wang operation descriptors.
[English / 中文 API reference](docs/API.html). [中文说明](README-CN.md).

## Usage

Declare a pinned dependency in your project manifest, then resolve it with `wang get`.
Use the published revision reported by GitHub rather than a moving branch.

```wang
import OpenApi;

fn main() {
    var doc = OpenApi.NewDocument("Game API", "1.0");
    var op = OpenApi.NewOperation(r"/players/{id}", "GET", "ReadPlayer", "Find player");
    op.Parameters.Push(OpenApi.NewParameter("id", "path", true, "integer"));
    op.Responses.Push(OpenApi.NewResponse("200", "Player", "object"));
    doc.Operations.Push(op);
    var result = OpenApi.Generate(doc);
    Assert(result.Ok);
    Io.Println(result.Json);
}
```

Validation checks required info, methods, duplicate operations and operation IDs,
template shapes, template parameters, supported parameter locations and schema
types, required response descriptions and response status keys. Output uses the
built-in Wang JSON encoder with literal object keys; arrays preserve declaration order, object field ordering follows the deterministic compiler serializer. Scope is primitive and flat object JSON schemas, explicit operations, JSON request/response content, bearer/API-key authorization metadata. No general schema composition, router adaptation or full OpenAPI validator is claimed. Use complete external validation for production.

## Local development

```sh
wang get .
wang test . --strict -j 1
wang test . --native --strict -j 1
wang run tools/GenerateDocs.wang > docs/API.html
```

Wang 1.0.9 on macOS arm64: five focused VM tests and five native tests passed.
The current compiler does not require the forthcoming const migration; mutable
descriptors and local variables use var. No GitHub Actions required.

## Request body and authorization metadata

Use `NewJsonRequestBody(required, schemaType)` and add it to
`Operation.RequestBodies` (at most one). Attach flat typed object properties
through `NewSchemaProperty(name, schemaType, required)` and `Properties`.
Object responses created by `NewResponse` also accept flat `Properties`.
Request bodies on GET, HEAD and TRACE are outside this generator's subset.

Declare bearer schemes via `NewBearerSecurity`, or API key schemes via
`NewApiKeySecurity` (header/query/cookie); add to `Document.SecuritySchemes`.
For an operation, add `NewSecurityRequirement()` alternatives to
`Operation.Security`, populated through `Names`. Names in one alternative
are AND; alternatives are OR. An empty alternative explicitly documents
anonymous access. Unknown or duplicate scheme names are rejected.

`Operation.RequiredRoles` emits the vendor extension `x-required-roles`.
Roles require a non-anonymous security alternative; this metadata never
verifies tokens, secrets or roles at runtime. Consumers must implement their
own authentication and authorization middleware.

Current macOS arm64: strict package and both test consumer checks pass.
The 9 original and 1 new literal-key VM cases plus 10 native cases pass.
Removed obsolete wang-json v0.1.0 and its lock; no Git dependencies. Paths are
grouped by exact map keys, all object fields inserted literally (no caller key
is interpreted as a JSON path), and independent bounded test-side JSONWire
lookup verifies dotted paths, numeric status/property keys, bracket, quote,
Unicode and duplicate properties. Byte ordering can differ from the old
serializer while semantic JSON and determinism are preserved. No full OpenAPI
validator or production authorization enforcement is claimed.

Canonical source uses `OpenApi` code-visible dependency/import alias, exact `src/Lib.wang` entry and unchanged Git distribution identity. Actual CWANG=0 Mac strict retirement19f2689: ownership clean and 10/10 existing synthetic VM tests. No new live endpoint/native/platform/production claim.
