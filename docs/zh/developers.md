# COROS MCP 开发者指南

[返回首页](../../README.zh.md) | [接入指南](getting-started.md) | [工具参考](tools.md) | [常见问题](faq.md) | [English](../en/developers.md)

## 适用范围

COROS MCP 让个人用户在 AI 平台上连接自己的 COROS 账号。我们欢迎各类 AI 应用、MCP 客户端和 Agent 接入。

以 [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a0694cbb2608191bbefb74ba810ab68) 为例，用户可以用自然语言提出需求。AI 根据任务选择并调用 COROS MCP 工具，帮助用户分析运动表现或制定训练计划。这也是我们推荐的接入方式。

**我们不建议将 COROS MCP 用作通用数据 API。**

- COROS MCP 会根据产品需求灵活调整工具定义。
- 持续批量轮询会增加服务器负载，影响服务稳定性。

如需高并发访问 COROS 数据，建议使用 [COROS Open API](https://github.com/coroslab/coros-open-api)。**Open API 与 MCP 的 OAuth 凭证不通用。**

## 调用原则

### 按需查询

根据用户的请求或预设任务调用工具。只查询任务所需的数据。

| 用户的任务 | 应用的调用方式 |
| --- | --- |
| 复盘一次跑步 | 先找到对应的运动记录。再查询该记录的详情。 |
| 每周生成训练报告 | 生成报告时，只查询该周的训练数据。 |

持续同步时，请尽量缩小查询范围。避免反复查询全部历史记录。

### 自动同步

如需定时同步，建议**轮询间隔不低于 1 小时**。请勿频繁轮询所有已授权账号。

我们计划于 2027 年 1 月推出 [MCP Events](../../changelog/CHANGELOG.zh.md#2026-12-17)。建议等该功能上线后，用事件通知触发同步。

### 使用限额

COROS MCP 可能限制工具的调用频率和使用量。部分工具另有限制，详见[工具参考](tools.md)。

### 工具兼容性

COROS MCP 会根据用户需求和 AI 平台的发展灵活调整工具。调整范围包括调用参数和返回内容。部分调整可能影响向后兼容性。

COROS MCP 的工具返回内容主要供 AI 理解和使用。部分工具返回文本，部分工具返回 JSON。请避免依赖固定的返回格式。

请以当前连接提供的工具定义为准。工具更新信息见[更新日志](../../changelog/CHANGELOG.zh.md)。

## 用户授权与数据保存

我们相信，用户有权决定自己的数据如何被使用和保存。

COROS 支持用户将自己的账号连接到信任的平台。但请注意，**用户授权平台连接 COROS，不代表同意平台保存数据。**

平台如需保存用户数据，应事先向用户明确说明数据的保存范围及用途，并取得用户的明确同意。

## 接入 COROS MCP

COROS MCP [支持自助接入](https://support.coros.com/hc/en-us/articles/53181619102996-Build-on-COROS-MCP)。如果你自行实现 OAuth 授权流程，请参阅 [MCP 授权规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)。

### 选择服务地址

默认使用 `https://mcp.coros.com/mcp`。若客户端不支持重定向，请按 COROS 账号所属地区选择[区域地址](getting-started.md#手动添加-mcp)。

### 获取 OAuth 配置

1. 收到 `401` 响应后，检查 `WWW-Authenticate` 响应头。
2. 使用 `resource_metadata` 指定的地址获取资源元数据。若无该字段，请访问当前域名下的 [`/.well-known/oauth-protected-resource/mcp`](https://mcp.coros.com/.well-known/oauth-protected-resource/mcp)。
3. 从资源元数据的 `authorization_servers` 读取授权服务器地址。
4. 从授权服务器的 `/.well-known/oauth-authorization-server` 获取 OAuth 配置。
5. 使用授权服务器公布的注册、授权和令牌端点。

### 动态客户端注册（DCR）

COROS MCP 支持应用自行注册 OAuth 客户端，无需提前申请。公共客户端无需 `client_secret`。注册时，将 `token_endpoint_auth_method` 设为 `none`。

远程回调使用 HTTPS。桌面应用可参考[官方 Skill 的本机回调地址](../../skill/coros_mcp_login_gateway/scripts/coros_mcp_login.py)。

1. 从 OAuth 配置中读取 `registration_endpoint`。
2. 通过该端点注册应用和回调地址。
3. 保存授权服务器返回的 `client_id`。

如果注册超时或响应丢失，请重新提交注册请求。应用名称和回调地址须与上次相同。如果已有注册记录，服务器会返回原有的 `client_id`。

如果回调使用动态端口，请在端口变化后测试授权流程。

### 请求用户授权

1. 使用带 PKCE 的授权码模式。
2. 将 `code_challenge_method` 设为 `S256`。
3. 如需自动续期，在授权时请求 `offline_access` 权限。

授权成功后，回调 URL 的查询参数包含授权码 `code`。如果请求包含 `state`，服务器会原样返回该值。请勿将完整的回调 URL 写入日志。

### 只读应用

[公开的 OAuth 配置](https://mcp.coros.com/.well-known/oauth-authorization-server)未列出独立的只读权限。`mcp.tools` 包含查询工具和写入工具。

只读应用应在发送 `tools/call` 前检查工具名。只允许调用所需的查询工具。

### 令牌有效期与续期

| 令牌 | 有效期 |
| --- | --- |
| 访问令牌 | 30 天 |
| 刷新令牌 | 180 天 |

每次刷新成功后，授权服务器都会签发新的刷新令牌。因此，用户通常无需每 180 天重新登录。

刷新访问令牌时，向 `token_endpoint` 发送 POST 请求。在请求正文中以表单格式提交以下参数。

| 参数 | 取值 |
| --- | --- |
| `grant_type` | 固定为 `refresh_token` |
| `client_id` | 用户授权时使用的客户端 ID |
| `refresh_token` | 最近一次签发的刷新令牌 |

### 令牌安全

- 加密传输和保存令牌。
- 不要将令牌写入日志或源代码。
- 多个设备共用一组令牌时，只允许一个设备或服务负责刷新。
- 同一连接一次只发送一个刷新请求。
- 刷新成功后，一起替换访问令牌和刷新令牌。
- 如果刷新令牌失效，请引导用户重新授权。

### 断开连接

用户断开连接后，按以下顺序操作。

1. 停止该连接的工具调用。
2. 停止自动刷新令牌。
3. 如需[撤销令牌](https://www.rfc-editor.org/rfc/rfc7009.html#section-2)，请向 `revocation_endpoint` 提交撤销请求。
   - 通过 `revocation_endpoint` 撤销当前应用的刷新令牌，不影响其他应用的独立授权。
4. 清除该连接的本地令牌。

## 调用工具

### 获取工具列表并调用工具

1. 连接后，调用 `tools/list` 获取工具列表。
2. 根据工具的 `inputSchema` 构造调用参数。
3. 使用 `tools/call` 调用工具。

如果缓存的工具定义与实际调用不符，请刷新工具列表。

### 判断运动记录是否完整

[`querySportRecords`](tools.md#querysportrecords) 默认查询最近 7 天的运动记录。`limit` 只限制单次返回的记录条数，默认值为 20。

该工具不返回分页游标或符合条件的记录总数。因此，不能仅凭返回条数判断记录是否完整。

如需全部历史记录，可从 COROS Training Hub [批量导出运动文件](https://support.coros.com/hc/en-us/articles/33125636125204-Bulk-Export-Historical-Activity-Data)。

### 处理调用错误和超时

收到响应后，检查 JSON-RPC 的 `error` 字段。若响应包含[工具结果](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)，请检查结果中的 `isError` 字段。

如果查询遇到临时错误，可延长重试间隔。

**写入请求超时后，请勿直接重试。** 服务器可能已写入数据。

先查询目标记录。只有确认写入未生效，才可重试。

## 反馈问题

**请勿公开授权码、令牌或用户的个人数据。**

通过 [GitHub Issues](https://github.com/coroslab/COROS-MCP/issues) 反馈问题时，请提供以下信息。

- 客户端名称和版本
- COROS 账号所属地区
- 问题发生的时间和时区
- 复现步骤和工具名称
- 脱敏后的错误信息
