# openapi

[English](README.md) | 简体中文

纯 Lin 零依赖 OpenAPI 3.1.0 文档构建器：支持类型安全建模、严格校验、确定性 JSON 序列化与防 XSS Swagger UI 页面渲染。

要求 **Lin `>=0.22.0`**（`github.com/linlang-dev/lin`）。

## 安装

```toml
[dependencies]
"lin-community/openapi" = "0.1.6"
```

## 特性

- **类型安全 OpenAPI 3.1.0 模型**：`Info`、`Contact`、`License`、`Server`、`Tag`、`PathItem`、`Operation`、`Parameter`、`MediaType`、`RequestBody`、`Response`、`SecurityScheme`、`SecurityRequirement`、`Components` 与 `SchemaRef`。
- **预分配与校验硬预算（`OpenApiLimits`）**：限制 `maxPaths`、`maxSchemas`、`maxOperationsPerPath`、`maxParamsPerOperation`、`maxJsonDepth`、`maxUrlLen`、`maxTitleLen`、`maxTagCount`、`maxServerCount`、`maxSecuritySchemes`。
- **严格校验（`Validate`）**：
  - HTTP 方法规范化（`get`、`put`、`post`、`delete`、`options`、`head`、`patch`、`trace`）。
  - 路径模板语法校验，并检查每个 `{param}` 均声明了 `required = true` 的 `path` 参数。
  - 拒绝重复 `(method, path)` 与重复 `operationId`（`DuplicateOperation`）。
  - 校验组件名称（`^[a-zA-Z0-9._-]+$`）、悬空 `#/components/schemas/<name>` `$ref` 与未知安全方案引用。
  - 拒绝非有限浮点数（`NaN`/`Inf`）并精确夹逼 JSON 嵌套深度（`maxJsonDepth`）。
- **确定性直写流式 JSON 输出（`ToJson` / `ToJsonPretty` / `ToJsonInto` / `ToJsonPrettyInto`）**：校验后直接按字典序流式写入 `StringBuilder`，无需构造中间 `json.Value` 树（与 `ToJsonValue().TryStringifyWith(sortKeys: true)` 逐字节完全一致）；并通过 O(1) 路径模板骨架冲突检测消除 `AddOperation` 的二次方扫描。
- **防 XSS HTML 渲染器（`RenderSwaggerHtml`、`RenderScalarHtml`、`RenderZeroCdnDocsHtml` 及零分配 `*Into` 变体）**：
  - 强拒 `javascript:`、`data:`、`vbscript:`、`file:` 等危险协议、协议相对 URL（`//...`）、反斜杠及控制字节（`\0`、`\r`、`\n`）。
  - 支持离线内网自托管 `scriptUrl` 与可选 `cssUrl`。
  - 内置 Lin 蓝青极简 `<style>` 覆盖（`#0EA5E9` → `#06B6D4` 主色、`#F8FAFC`/`#FFFFFF` 表面色、`#E2E8F0` 边框、`#0F172A`/`#64748B` 文本色、`10px`/`6px` 圆角、隐藏默认土绿顶栏、清晰等宽 HTTP 方法徽章，且不含任何外部品牌 Logo）。
  - 对 `title` 与 URL 执行 HTML 转义与 JS 字符串转义（转义 `<`、`>`、`/`、`&`、引号、控制字符与 U+2028/U+2029）。
- **统一结构化错误（`OpenApiError`）**：`InvalidSpec`、`DuplicateOperation`、`InvalidUrl`、`LimitExceeded`。

## 快速上手

```lin
import openapi
import std.json

fun BuildSpec() -> String ! openapi.OpenApiError {
	var doc = openapi.OpenApiDoc.New("Orders API", "1.0.0")
	try doc.AddServer("https://api.example.com/v1", "Production")
	try doc.AddTag("orders", "订单管理")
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
		summary: "按 ID 查询订单"
		tags: ["orders"]
		parameters: [openapi.Parameter.PathParam("id", "订单 ID", json.Value.Obj(idSchema))]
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

## 公开 API 概览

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

## 安全说明

- `specUrl`、`scriptUrl`、`cssUrl` 及服务器 URL 拒绝非 `http`/`https` 协议（含 `javascript:`、`data:`、`vbscript:`、`file:`）、协议相对 URL（`//...`）、反斜杠以及 ASCII 控制字节（含 `\r`、`\n`、`\0`）。
- `RenderSwaggerHtml` 在 HTML 与 JS 字符串双上下文中转义 `title`，确保 `</script><script>alert(1)</script>` 等载荷无法跳出 `<title>` 或 `<script>` 标签。
- `domId` 限定为 `[a-zA-Z0-9_-]{1,64}`。
- `OpenApiLimits` 对路径数、Schema 数、单路径操作数、单操作参数数、JSON 嵌套深度、URL 长度与标题长度执行硬上限保护。

## 性能基准（Performance Baselines）

测于官方 **Lin `0.22.0`**（`aarch64-macos`，`lin bench --opt speed --time 100ms --samples 3`）：

| 基准项 | `0.1.5` 中位数 | `0.1.6` 中位数 | 变化 | `0.1.6` B/op | `0.1.6` allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchBuild100Paths` | 345.0 us | 260.2 us | **-24.6%** | 325.7 KB | 1,984 |
| `BenchSerializeJson`（50 路径，含校验与排序输出） | 243.9 us | 186.5 us | **-23.6%** | 27.6 KB | 31 |
| `BenchSerializeJsonInto`（50 路径，复用 `StringBuilder`） | 243.0 us | 176.4 us | **-27.4%** | 7.4 KB | 29 |
| `BenchRenderHtml` | 1.9 us | 1.7 us | **-15.1%** | 4.6 KB | 2 |
| `BenchRenderHtmlInto`（复用 `StringBuilder`） | 1.1 us | 742.2 ns | **-30.5%** | 0 B | 0 |
| `BenchValidateDoc`（100 路径） | 192.9 us | 138.3 us | **-28.3%** | 10.7 KB | 29 |

## 已知限制（Known Limitations）

- 需显式注册路由与元信息（不支持运行时反射扫描路由）。
- 不包含客户端/服务端代码生成器。
- `RenderSwaggerHtml` 仅生成引用调用方 `scriptUrl`（内网自托管或 HTTPS CDN）的最小 HTML 页面，不内置 Swagger UI 前端资源文件。
- 为严格防御脚本跳出，`RenderSwaggerHtml` 对 `title` 执行 HTML + JS 双重转义；请勿传入已 HTML 转义的标题。
- 若直接修改 `OpenApiDoc` 公开字段，需在调用 `Validate()` 或 `ToJson()` 时统一触发完整校验。
- `components.schemas` 仅做结构深度、有限数值及本地 `#/components/schemas/` `$ref` 存在性校验；完整的 JSON Schema 实例校验请配合 `json-schema` 包使用。

## 开发与自检

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin bench --opt speed --time 100ms --samples 3 .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
