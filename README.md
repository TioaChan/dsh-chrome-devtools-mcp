# Chrome DevTools MCP（DSH 配置型 bundle）

把 [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) 接入 DSH，
以 `--no-usage-statistics --no-performance-crux` 启动（关闭 Google 使用统计上报，
以及性能工具向 Google CrUX API 发送 trace URL）。

- 服务器：`chrome-devtools`，stdio 传输
- 启动命令：`/opt/homebrew/bin/node /opt/homebrew/lib/node_modules/chrome-devtools-mcp/out/Default/gen/src/bin/chrome-devtools-mcp.js --no-usage-statistics --no-performance-crux`
- 包版本：chrome-devtools-mcp 1.13.0（`/opt/homebrew/bin/npm install -g chrome-devtools-mcp@latest`）
- 工具名：`mcp__chrome-devtools__*`；首次调用工具时才会启动 Chrome
- 该目录通过 `link:` 被 profile 依赖，请勿移动或删除；升级见下

## 升级

```sh
/opt/homebrew/bin/npm install -g chrome-devtools-mcp@latest
```

若升级后入口脚本路径变化，同步修改本目录的 `cordis.patch.yml`。

## 卸载

在 DSH 的 **Plugins** 页移除 `@local/dsh-chrome-devtools-mcp` bundle，
然后可删除本目录。
