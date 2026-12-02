## 浏览器使用

- 需要浏览器交互时，优先使用 `agent-browser`，并读取其现有 skill。
- 普通网页访问沿用 `~/.agent-browser/config.json` 的默认配置，使用独立会话。
- 用户明确要求查看当前浏览器页面时，使用 `--auto-connect` 连接现有 Chrome。
