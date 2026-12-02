# OpenAI Codex 报错用不了怎么修？403 Forbidden、1455 端口冲突、WSL 回调与 429 限额排查手册（2026）

> 面向开发者的 OpenAI Codex（CLI / VS Code 插件 / 桌面端）高频报错排障清单：覆盖 `Token exchange failed: 403 Forbidden`、`os error 10013`（1455 端口冲突）、WSL 无法接收浏览器回调、`Connection failed` 与 `429 Usage Limit`。

---

## 一、高频报错速查表

| 报错关键词 | 常见根因 | 快速解决命令 / 动作 |
| :--- | :--- | :--- |
| `Token exchange failed: 403 Forbidden` | 本地 `~/.codex/auth.json` 残留旧凭证，或出口 IP 不在支持地区 | 退出进程，删除旧 `auth.json` 并切换支持地区后重登 |
| 浏览器授权成功但终端卡住 / `os error 10013` | 本地 `1455` 回调端口被占用、Windows 保留端口冲突或 WSL 网络隔离 | 改用设备码授权：`codex login --device-auth` |
| `Connection failed: error sending request` | 后台守护进程卡死，或 `127.0.0.1` / `localhost` 未走直连绕过 | 关闭旧终端，确保回环地址直连，运行 `codex --no-daemon` |
| `429 Too Many Requests` / `Usage Limit` | 当前 Plus 账号滑动窗口期 Codex 额度触顶 | 等待窗口期重置，或升级至 Pro 100 / 200 / 500 档位 |
| 强制跳转 `/add-phone` 提示「电话号码是必填项」 | 触发 Codex 专项短信风控验证（+86 通常不支持） | 使用支持地区的海外实卡完成一次性短信验证 |

---

## 二、修复 `403 Forbidden`：清理本地 `.codex/auth.json` 残留

如果你以前登录过其他账号、切换过 API Key 或换过网络出口，Codex 本地目录往往残留失效的官方令牌，从而在刷新 Token 时报 `403 Forbidden: Country, region, or territory not supported`：

1. 完全退出 Codex 桌面端、VS Code 窗口和所有终端进程。
2. 清理本地凭证文件：
   - **Windows**：`C:\Users\<你的用户名>\.codex\auth.json`
   - **macOS / Linux / WSL**：`~/.codex/auth.json`
3. 确认当前网络环境出口位于 OpenAI 官方支持地区后重新登录。

---

## 三、修复 `1455` 端口冲突、Windows `10013` 与 WSL 登录转圈

Codex 默认通过本地 `http://localhost:1455` 接收 OAuth 回调。在 **WSL2、SSH 远程服务器、Docker 容器** 或 Windows 保留端口冲突场景下，直接改用官方设备码登录最稳妥：

```bash
# 1. 清除旧登录态
codex logout

# 2. 使用设备码授权（绕过本地 1455 端口回调）
codex login --device-auth

# 3. 若后台守护进程卡死报 Connection failed，可无守护启动验证
codex --no-daemon
```

> **WSL 补充技巧**：也可以先在 Windows PowerShell 里完成 `codex login`，再把 `C:\Users\<用户名>\.codex\auth.json` 复制到 WSL 内的 `~/.codex/auth.json`。同时务必确认本地网络设置已将 `localhost` 与 `127.0.0.1` 加入直连绕过列表。

---

## 四、遇到 `/add-phone` 手机验证或 429 额度上限怎么办？

- **手机验证弹窗**：Codex 访问代码库权限较高，部分账号登录桌面端或终端时会强制要求验证海外手机号（无法用邮箱或 2FA 替代）。详细实操与免验规律见 [ChatGPT 桌面端弹出「电话号码是必填项」排查指南](https://aiytw.com/guide/chatgpt-zhuomian-shouji-yanzheng-zenme-guo)，需要美国实卡单次接码可参考 [Codex 手机验证一次性 CDK](https://aiytw.com/products/jiema)。
- **429 额度触顶**：高频重构多文件代码库时，Plus 账号容易触达周期限额；重度工程用户可对比 [ChatGPT Plus 与 Pro 档位区别](https://aiytw.com/guide/chatgpt-plus-vs-pro) 与 [ChatGPT 菲区代充（支持 Plus 补差价升级 Pro 100/200/500）](https://aiytw.com/products/chatgpt-plus-cdk)。
- **更多完整排错与 FAQ**：[OpenAI Codex 报错用不了怎么解决（403 / 回调 / 限额全手册）](https://aiytw.com/guide/codex-baocuo-403-denglu-shibai-jiejue)。
