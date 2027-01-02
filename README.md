# openapi

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency OpenAPI 3.1.0 document builder, strict validator, deterministic JSON serializer, and XSS-safe Swagger UI HTML renderer.

Requires **Lin `>=0.22.0`** (`github.com/linlang-dev/lin`).

## Installation

```toml
[dependencies]
"lin-community/openapi" = "0.1.6"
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
- **Deterministic direct-streaming JSON output (`ToJson` / `ToJsonPretty` / `ToJsonInto` / `ToJsonPrettyInto`)**: validated and streamed directly in sorted key order at every nesting level without building an intermediate `json.Value` DOM (byte-for-byte identical to `ToJsonValue().TryStringifyWith(sortKeys: true)`). O(1) path-template skeleton collision tracking eliminates quadratic `AddOperation` scans.
- **XSS-safe HTML renderers (`RenderSwaggerHtml`, `RenderScalarHtml`, `RenderZeroCdnDocsHtml`, plus zero-alloc `*Into` variants)**:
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
- `ToJson() -> String ! OpenApiError` / `ToJsonInto(sb: StringBuilder) -> Unit ! OpenApiError`
- `ToJsonPretty(indent) -> String ! OpenApiError` / `ToJsonPrettyInto(indent, sb: StringBuilder) -> Unit ! OpenApiError`
- `RenderSwaggerHtml(specUrl, title, scriptUrl)` / `RenderSwaggerHtmlWith(opts)` / `RenderSwaggerHtmlInto(opts, sb)`
- `RenderScalarHtml(specUrl, title, scriptUrl)` / `RenderScalarHtmlWith(opts)` / `RenderScalarHtmlInto(opts, sb)`
- `RenderZeroCdnDocsHtml(doc)` / `RenderZeroCdnDocsHtmlInto(doc, sb)` / `doc.RenderDocsHtml()`
- `EscapeHtml(s)` / `EscapeHtmlInto(s, sb)` / `EscapeJsString(s)` / `EscapeJsStringInto(s, sb)` / `SchemaRef(name)` / `NormalizePathTemplate(path)`

## Security Notes

- `specUrl`, `scriptUrl`, `cssUrl`, and server URLs reject non-`http`/`https` schemes (including `javascript:`, `data:`, `vbscript:`, `file:`), protocol-relative URLs (`//...`), backslashes, and ASCII control bytes (including `\r`, `\n`, and `\0`).
- `RenderSwaggerHtml` escapes `title` in both HTML and JavaScript string contexts so payloads such as `</script><script>alert(1)</script>` cannot break out of the `<title>` element or inline `<script>` tag.
- `domId` is restricted to `[a-zA-Z0-9_-]{1,64}`.
- `OpenApiLimits` enforces hard bounds on paths, schemas, operations per path, parameters per operation, JSON nesting depth, URL lengths, and title lengths.

## Performance Baselines

Measured with the official `Lin 0.22.0` toolchain (`--opt speed`, `lin bench --opt speed --time 100ms --samples 3`) on `aarch64-macos`:

| Benchmark | `0.1.5` Median | `0.1.6` Median | Delta | `0.1.6` B/op | `0.1.6` allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchBuild100Paths` | 345.0 us | 260.2 us | **-24.6%** | 325.7 KB | 1,984 |
| `BenchSerializeJson` (50 paths, validate + sorted JSON) | 243.9 us | 186.5 us | **-23.6%** | 27.6 KB | 31 |
| `BenchSerializeJsonInto` (50 paths, reusable `StringBuilder`) | 243.0 us | 176.4 us | **-27.4%** | 7.4 KB | 29 |
| `BenchRenderHtml` | 1.9 us | 1.7 us | **-15.1%** | 4.6 KB | 2 |
| `BenchRenderHtmlInto` (reusable `StringBuilder`) | 1.1 us | 742.2 ns | **-30.5%** | 0 B | 0 |
| `BenchValidateDoc` (100 paths) | 192.9 us | 138.3 us | **-28.3%** | 10.7 KB | 29 |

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
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin bench --opt speed --time 100ms --samples 3 .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
