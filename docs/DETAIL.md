# IM 代理覆盖

将 IM bundle 隔离的 `im-http` 服务的联网请求改走本地 HTTP 代理。

## 作用

内置 IM bundle 的 `im-http`（`cordis-plugin-http`，`isolate: http: im`）默认直连。本补丁用相同 id 覆盖该行的 `config`，加入 `proxyAgent`，使 IM 的注册、连通性检查、消息收发等所有走 `ctx.http` 的请求经代理转发。

- 只影响 IM 隔离的 http 实例，不影响 DSH 其他功能的联网方式。
- `config` 为整体替换，已一并保留 `timeout: 120000`。

## 前提

代理服务需在启动 DSH NEXT 之前运行，监听 `127.0.0.1:10808`。

## 使用

1. 启用本插件。
2. 在插件设置中启用 IM bundle（`@deepseek-ai/dsh-im-bundle`）。
3. 创建机器人，IM 请求即经代理。
