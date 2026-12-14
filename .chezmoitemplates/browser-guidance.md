## 浏览器使用

- 需要浏览器交互时，优先使用 `agent-browser`，并读取其现有 skill。
- 普通网页访问沿用 `~/.agent-browser/config.json` 的默认配置，使用独立会话。
- 自动化默认禁用扩展：复用的 profile 副本可能重新初始化扩展、抢占活动标签并引发高负载或操作超时。仅任务明确依赖扩展时临时覆盖启动参数。
- 用户明确要求查看当前浏览器页面时，使用 `--auto-connect` 连接现有 Chrome。
- 排障优先运行 `agent-browser doctor --offline --quick`；需要验证 CDN 连通性或真实启动时，再在具备相应权限的环境中运行完整诊断。
- 沙箱中启动浏览器或 daemon 前，按当前 Agent 的权限机制确保可写 `~/.agent-browser` 并建立本地通信；会话锁的 `Operation not permitted` 按权限问题处理，不因此重装或运行 `doctor --fix`。
