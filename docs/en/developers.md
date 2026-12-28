# COROS MCP Developer Guide

[Home](../../README.md) | [Setup Guide](getting-started.md) | [Tool Guide](tools.md) | [FAQ](faq.md) | [中文](../zh/developers.md)

## When to use COROS MCP

COROS MCP lets individual users connect their COROS accounts to AI platforms. We welcome integrations with AI applications, MCP clients, and AI agents.

For example, a user can ask [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a0694cbb2608191bbefb74ba810ab68) to review a run or create a training plan. ChatGPT selects and calls the COROS MCP tools it needs for that task. We recommend this approach.

**We do not recommend using COROS MCP as a general-purpose data API.**

- COROS can change tool definitions as product requirements change.
- Frequent polling across many accounts increases the load on the server. This can affect service reliability.

If your application needs to send many concurrent requests, we recommend [COROS Open API](https://github.com/coroslab/coros-open-api). **COROS Open API and COROS MCP require separate OAuth credentials.**

## Guidelines for tool calls

### Request only the data you need

Call tools for a user request or a scheduled task. Request only the data that the task requires.

| User task | How to request the data |
| --- | --- |
| Review a run | Find the activity record. Then get the details for that activity. |
| Create a weekly training report | When you create the report, get only the data for that week. |

For regular synchronization, keep each query as narrow as possible. Do not request the full activity history each time.

### Automatic synchronization

For scheduled synchronization, we recommend **at least 1 hour between polls**. Avoid frequent polls of all authorized accounts.

We plan to introduce [MCP Events](../../changelog/CHANGELOG.md#2026-12-17) in January 2027. When this feature becomes available, we recommend that you use event notifications to start synchronization.

### Usage limits

COROS MCP may limit the frequency and total number of tool calls. Some tools have additional limits. See the [Tool Guide](tools.md).

### Tool compatibility

COROS can change tools as user needs and AI platforms change. These changes can affect input parameters and tool results. Some changes can break compatibility with earlier versions.

COROS MCP provides tool results primarily for AI applications to interpret. Some tools return text. Other tools return JSON. Do not rely on a fixed response format.

Use the tool definitions for the current connection. See the [Changelog](../../changelog/CHANGELOG.md) for updates.

## User authorization and data storage

We believe users have the right to decide how others use and store their data.

Users can connect their COROS accounts to platforms they trust. **Authorization to connect to COROS does not imply consent to store user data.**

Tell users exactly which data your platform intends to store and why. Get their explicit consent before you store the data.

## Connect to COROS MCP

COROS MCP supports [self-service integration](https://support.coros.com/hc/en-us/articles/53181619102996-Build-on-COROS-MCP). If you implement the OAuth flow yourself, see the [MCP authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization).

### Select the server URL

Use `https://mcp.coros.com/mcp` by default. If your client cannot follow redirects, select the [regional URL](getting-started.md#add-mcp-manually) for the user's COROS account.

### Get the OAuth configuration

1. When you receive a `401` response, check the `WWW-Authenticate` header.
2. Get the resource metadata from the URL in `resource_metadata`. If the header omits this parameter, use [`/.well-known/oauth-protected-resource/mcp`](https://mcp.coros.com/.well-known/oauth-protected-resource/mcp) on the current host.
3. Read the authorization server URL from `authorization_servers` in the resource metadata.
4. Get the OAuth configuration from `/.well-known/oauth-authorization-server` on the authorization server.
5. Use the registration, authorization, and token endpoints in this configuration.

### Dynamic client registration (DCR)

You can register an OAuth client without prior approval. A public client does not need a `client_secret`. For a public client, set `token_endpoint_auth_method` to `none` during registration.

Use HTTPS for remote callback URLs. For desktop applications, see the [local callback URL in the official COROS Skill](../../skill/coros_mcp_login_gateway/scripts/coros_mcp_login.py).

1. Read `registration_endpoint` from the OAuth configuration.
2. Use this endpoint to register your application and its callback URL.
3. Save the `client_id` that the authorization server returns.

If the registration request times out or you lose the response, send the request again. Use the same application name and callback URL. If the registration already exists, the server returns the original `client_id`.

If the callback URL uses a dynamic port, test the authorization flow after the port changes.

### Request user authorization

1. Use the authorization code flow with Proof Key for Code Exchange (PKCE).
2. Set `code_challenge_method` to `S256`.
3. For automatic token renewal, request the `offline_access` scope during authorization.

After successful authorization, the server returns the authorization code in the `code` query parameter of the callback URL. If the request includes `state`, the server returns the same value. Do not log the full callback URL.

### Read-only applications

The [public OAuth configuration](https://mcp.coros.com/.well-known/oauth-authorization-server) does not list a separate read-only scope. The `mcp.tools` scope includes tools that read data and tools that write data.

For a read-only application, check the tool name before you send a `tools/call` request. Allow only the read-only tools that the application needs.

### Token lifetime and renewal

| Token | Lifetime |
| --- | --- |
| Access token | 30 days |
| Refresh token | 180 days |

The authorization server issues a new refresh token after each successful refresh. Users usually do not need to sign in again every 180 days.

To refresh the access token, send a POST request to `token_endpoint`. Include these parameters as form data in the request body.

| Parameter | Value |
| --- | --- |
| `grant_type` | `refresh_token` |
| `client_id` | The client ID from the original authorization request |
| `refresh_token` | The most recent refresh token from the authorization server |

### Token security

- Encrypt tokens during transmission and storage.
- Do not put tokens in logs or source code.
- If devices share tokens, assign one device or service to refresh them.
- Send only one refresh request at a time for each connection.
- After a successful refresh, replace the access token and the refresh token together.
- If the refresh token becomes invalid, ask the user to authorize access again.

### Disconnect an account

When a user disconnects an account, complete these steps in sequence.

1. Stop tool calls for this connection.
2. Stop automatic token renewal for this connection.
3. If you need to [revoke a token](https://www.rfc-editor.org/rfc/rfc7009.html#section-2), send a revocation request to `revocation_endpoint`.
   - If you revoke this application's refresh token through `revocation_endpoint`, other applications keep their separate authorizations.
4. Delete the local tokens for this connection.

## Use tools

### List and call tools

1. After you connect, call `tools/list` to get the list of tools.
2. Use the tool's `inputSchema` to prepare the arguments.
3. Use `tools/call` to call the tool.

If the cached tool definitions no longer match the tools, get the list again.

### Check whether you have all activity records

By default, [`querySportRecords`](tools.md#querysportrecords) returns activity records for the last 7 days. The `limit` parameter sets the maximum number of records per response. The default is 20.

The tool does not return a pagination cursor or the total number of matching records. You cannot tell from the record count alone whether the response includes all matching records.

For a complete activity history, you can [export activity files in bulk](https://support.coros.com/hc/en-us/articles/33125636125204-Bulk-Export-Historical-Activity-Data) from COROS Training Hub.

### Handle errors and timeouts

Check the `error` field in the JSON-RPC response. If the response includes a [tool result](https://modelcontextprotocol.io/specification/2025-11-25/server/tools), check its `isError` field.

If a query fails because of a temporary error, you can wait longer between retries.

**If a write request times out, do not retry it immediately.** The server may have saved the data.

Check the affected record first. Retry the request only if you confirm that the server did not apply the change.

## Report a problem

**Do not share authorization codes, tokens, or personal data in public.**

Include this information when you report a problem through [GitHub Issues](https://github.com/coroslab/COROS-MCP/issues).

- Client name and version
- Region of the COROS account
- Date, time, and time zone of the problem
- Steps to reproduce the problem and names of the tools you called
- Error messages with sensitive information removed
