# wang-openapi

Deterministic OpenAPI 3.1 JSON documents from explicit Wang operation descriptors.
[English / 中文 API reference](docs/API.html). [中文说明](README-CN.md).

## Usage

Declare a pinned dependency in your project manifest, then resolve it with `wang get`.
Use the published revision reported by GitHub rather than a moving branch.

```wang
import openapi;

fn main() {
    var doc = openapi.NewDocument("Game API", "1.0");
    var op = openapi.NewOperation(r"/players/{id}", "GET", "ReadPlayer", "Find player");
    op.Parameters.Push(openapi.NewParameter("id", "path", true, "integer"));
    op.Responses.Push(openapi.NewResponse("200", "Player", "object"));
    doc.Operations.Push(op);
    var result = openapi.Generate(doc);
    Assert(result.Ok);
    Io.Println(result.Json);
}
```

Validation checks required info, methods, duplicate operations and operation IDs,
template shapes, template parameters, supported parameter locations and schema
types, required response descriptions and response status keys. Output uses the
pinned wang-json library and preserves declaration order. Scope is primitive
schemas, explicit operations, and JSON response content. No request bodies,
components, security schemes, schema inference, router adaptation, or general
OpenAPI validator is claimed. Use complete external validation for production.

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
