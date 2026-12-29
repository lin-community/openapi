# openapi

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency OpenAPI 3.1.0 document builder, strict validator, deterministic JSON serializer, and XSS-safe Swagger UI HTML renderer.

Requires **Lin `>=0.22.0`** (`github.com/linlang-dev/lin`).

## Installation

```toml
[dependencies]
"lin-community/openapi" = "0.1.2"
```

## Features

- **Type-safe OpenAPI 3.1.0 model**: `Info`, `Contact`, `License`, `Server`, `Tag`, `PathItem`, `Operation`, `Parameter`, `MediaType`, `RequestBody`, `Response`, `SecurityScheme`, `SecurityRequirement`, `Components`, and `SchemaRef`.
- **Pre-allocation & validation limits (`OpenApiLimits`)**: bounded `maxPaths`, `maxSchemas`, `maxOperationsPerPath`, `maxParamsPerOperation`, `maxJsonDepth`, `maxUrlLen`, `maxTitleLen`, `maxTagCount`, `maxServerCount`, and `maxSecuritySchemes`.
- **Strict validation (`Validate`)**:
  - HTTP method normalization (`get`, `put`, `post`, `delete`, `options`, `head`, `patch`, `trace`).
  - Path template syntax checks and verification that every `{param}` has a matching required `path` parameter.
  - Duplicate `(method, path)` and duplicate `operationId` rejection (`DuplicateOperation`).
  - Component key validation (`^[a-zA-Z0-9._-]+$`), dangling `#/components/schemas/<name>` `$ref` checks, and unknown security scheme checks.
  - Finite-number and exact JSON nesting depth enforcement (`maxJsonDepth`).
- **Deterministic JSON output (`ToJson` / `ToJsonPretty`)**: validated and serialized with `std.json` (`TryStringifyWith` / `StringifyConfig`) using sorted keys at every nesting level. In `0.1.2`, migrated to `std.json.{Value, ParseConfig, StringifyConfig}` and skipped per-path/per-operation `Map` allocations during validation.
- **XSS-safe Swagger UI HTML (`RenderSwaggerHtml` / `RenderSwaggerHtmlWith`)**:
  - Rejects dangerous URL schemes (`javascript:`, `data:`, `vbscript:`, `file:`), protocol-relative URLs (`//...`), backslashes, and control bytes (`\0`, `\r`, `\n`).
  - Supports offline/intranet self-hosted `scriptUrl` and optional `cssUrl`.
  - Includes inline Lin cyan editorial `<style>` overrides (`#0EA5E9` → `#06B6D4` accent, `#F8FAFC`/`#FFFFFF` surfaces, `#E2E8F0` borders, `#0F172A`/`#64748B` text, `10px`/`6px` radii, hidden default green topbar, crisp monospace HTTP method badges, and zero external brand logos).
  - Applies HTML escaping and JS string escaping (`<`, `>`, `/`, `&`, quotes, control bytes, U+2028/U+2029) to `title` and URLs.
- **Structured errors (`OpenApiError`)**: `InvalidSpec`, `DuplicateOperation`, `InvalidUrl`, and `LimitExceeded`.

## Quick Start

```lin
import openapi
import std.json

fun BuildSpec() -> String ! openapi.OpenApiError {
	var doc = openapi.OpenApiDoc.New("Orders API", "1.0.0")
	try doc.AddServer("https://api.example.com/v1", "Production")
	try doc.AddTag("orders", "Order management")
	try doc.AddBearerAuth("bearerAuth")

	let orderProps: Map[String, json.Value] = [:]
	let idSchema: Map[String, json.Value] = [:]
	idSchema.Set("type", json.Value.Str("integer"))
	orderProps.Set("id", json.Value.Obj(idSchema))

	let orderSchema: Map[String, json.Value] = [:]
	orderSchema.Set("type", json.Value.Str("object"))
	orderSchema.Set("properties", json.Value.Obj(orderProps))
	try doc.AddSchema("Order", json.Value.Obj(orderSchema))

	let responses: Map[String, openapi.Response] = [:]
	responses.Set("200", openapi.Response.JsonRef("Order found", "Order"))

	let op = openapi.Operation{
		operationId: "getOrder"
		summary: "Get order by ID"
		tags: ["orders"]
		parameters: [openapi.Parameter.PathParam("id", "Order ID", json.Value.Obj(idSchema))]
		responses: responses
		security: [openapi.SecurityRequirement{ name: "bearerAuth" }]
	}
	try doc.AddOperation("GET", "/orders/{id}", op)
	doc.ToJson()
}

fun BuildDocsPage() -> String ! openapi.OpenApiError {
	openapi.RenderSwaggerHtml("/openapi.json", "Orders API Docs", "/assets/swagger-ui-bundle.js")
}
```

## Public API Summary

- `OpenApiDoc.New(title, version)` / `OpenApiDoc.NewWithLimits(title, version, limits)`
- `AddServer(url, description) ! OpenApiError`
- `AddTag(name, description) ! OpenApiError`
- `AddBearerAuth(name) ! OpenApiError`
- `AddApiKeyAuth(name, headerName) ! OpenApiError`
- `AddSecurityScheme(scheme) ! OpenApiError`
- `AddSchema(name, jsonSchema) ! OpenApiError`
- `AddOperation(method, path, op) ! OpenApiError`
- `Validate() ! OpenApiError`
- `ToJsonValue() -> json.Value ! OpenApiError`
- `ToJson() -> String ! OpenApiError`
- `ToJsonPretty(indent) -> String ! OpenApiError`
- `RenderSwaggerHtml(specUrl, title, scriptUrl) -> String ! OpenApiError`
- `RenderSwaggerHtmlWith(opts: SwaggerHtmlOptions) -> String ! OpenApiError`
- `EscapeHtml(s)` / `EscapeJsString(s)` / `SchemaRef(name)`

## Security Notes

- `specUrl`, `scriptUrl`, `cssUrl`, and server URLs reject non-`http`/`https` schemes (including `javascript:`, `data:`, `vbscript:`, `file:`), protocol-relative URLs (`//...`), backslashes, and ASCII control bytes (including `\r`, `\n`, and `\0`).
- `RenderSwaggerHtml` escapes `title` in both HTML and JavaScript string contexts so payloads such as `</script><script>alert(1)</script>` cannot break out of the `<title>` element or inline `<script>` tag.
- `domId` is restricted to `[a-zA-Z0-9_-]{1,64}`.
- `OpenApiLimits` enforces hard bounds on paths, schemas, operations per path, parameters per operation, JSON nesting depth, URL lengths, and title lengths.

## Performance Baselines

Historical baseline measured with `lin bench . --samples 5 --time 300ms` on **Lin `0.20.2`** (`aarch64-macos`), prior to `0.1.2` `std.json` migration and validation allocation reductions:

| Benchmark | Median | +/- | Mean | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchBuild100Paths` | 4.3 ms | 59.0% | 5.2 ms | 398.8 KB | 2874 |
| `BenchSerializeJson` (50 paths, validates + sorted JSON) | 7.0 ms | 10.2% | 7.1 ms | 548.6 KB | 3796 |
| `BenchRenderHtml` | 18.9 us | 51.8% | 23.8 us | 1.1 KB | 8 |
| `BenchValidateDoc` (100 paths) | 3.0 ms | 27.4% | 3.0 ms | 98.0 KB | 1016 |

## Known Limitations

- Routes and metadata must be registered explicitly (no runtime reflection or automatic route scanning).
- No client/server code generator is included.
- `RenderSwaggerHtml` emits a minimal HTML shell referencing the caller-provided `scriptUrl` (self-hosted intranet bundle or HTTPS CDN URL); it does not bundle Swagger UI JavaScript assets.
- `title` in `RenderSwaggerHtml` is double-escaped (HTML-escaped then JS-string-escaped) for strict breakout defense; avoid passing already-HTML-escaped titles.
- Direct field mutation on `OpenApiDoc` bypasses incremental `AddOperation` checks until `Validate()` or `ToJson()` is called.
- JSON Schema semantics inside `components.schemas` are validated for structural limits, finite numbers, and local `#/components/schemas/` `$ref` existence; full draft-2020-12 instance validation is outside scope (use `json-schema`).

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 300ms
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
