# wang-openapi

从 Wang 显式操作描述符生成确定性 OpenAPI 3.1 JSON 文档。
[中英文 API 参考](docs/API.html) 中列出构造器、生成接口和限制。

支持校验重复路径操作、模板形状、路径参数、操作 ID、参数位置、
基础 Schema 类型和 HTTP 响应状态。使用 Wang 内置 JSON 编码，键按字面值处理；数组保持声明顺序，映射键顺序由确定性序列化器决定。
支持下述 JSON 请求体、扁平对象属性和认证授权元数据；不包含通用 Schema 组合、路由自动推断或完整 OpenAPI 规范校验。
生产使用应再执行完整规范校验。

本机验证命令与代码示例见 [英文 README](README.md)。

## 请求体与认证授权元数据

使用 `NewJsonRequestBody(required, schemaType)` 添加到
`Operation.RequestBodies`（最多一个）。扁平 object 属性通过
`NewSchemaProperty(name, schemaType, required)` 加入 `Properties`；
object 类型响应同样支持 `Properties`。GET、HEAD、TRACE 请求体不在本子集内。

通过 `NewBearerSecurity` / `NewApiKeySecurity` 声明 bearer / API Key
并添加到 `Document.SecuritySchemes`；使用 `NewSecurityRequirement()`
构造 `Operation.Security` 的认证候选，其 `Names` 内为 AND、候选间为 OR。
空候选显式表示匿名。未知或重复方案名拒绝。

`Operation.RequiredRoles` 输出扩展字段 `x-required-roles`，须声明非匿名认证
候选，**仅供文档和工具使用，不执行身份或权限验证**。实际运行时由中间件负责。

当前 macOS arm64 严格包和两个测试调用者检查通过。移除旧 wang-json v0.1.0
和对应锁，无 Git 依赖；路径使用精确映射键，所有对象键按字面值写入，不将
用户键解释为 JSON 路径。原有 9 项及新增字面键 1 项 VM、Native 10 项通过。
独立 JSONWire 测试查找验证点号路径、数字状态码/属性、括号、引号、Unicode
及重复键拒绝；对象字段顺序可以与旧序列化器不同，但保持确定性和 JSON 语义。
不宣称全依赖严格验收或生产认证授权。

Canonical source uses `OpenApi` code-visible dependency/import alias, exact `src/Lib.wang` entry and unchanged Git distribution identity. Actual CWANG=0 Mac strict retirement19f2689: ownership clean and 10/10 existing synthetic VM tests. No new live endpoint/native/platform/production claim.
