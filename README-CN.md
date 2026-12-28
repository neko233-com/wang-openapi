# wang-openapi

从 Wang 显式操作描述符生成确定性 OpenAPI 3.1 JSON 文档。
[中英文 API 参考](docs/API.html) 中列出构造器、生成接口和限制。

支持校验重复路径操作、模板形状、路径参数、操作 ID、参数位置、
基础 Schema 类型和 HTTP 响应状态。通过 wang-json 编码，并保持声明顺序。
不包含请求体、组件、安全方案、路由自动推断或通用 OpenAPI 规范校验。
生产使用应再执行完整规范校验。

本机验证命令与代码示例见 [英文 README](README.md)。
