# AYai Codex 急救箱 v0.2.0（免费开源）：网页能用但 Codex 桌面端一直重连、身份验证不可用一键排查

> 独立开源 Windows x64 本地桌面排查工具（MIT License，公开内测版，非 OpenAI / Microsoft 官方工具）：把 Codex 安装位置、本地 `app-server` 服务、配置文件、本机代理端口、模型额度与官方平台容量分开判断，智能匹配端口并先预览修复方案，确认后才执行且支持一键恢复原始设置。

## 一、下载地址与 SHA-256 校验

- **阿杨ai源头官网直链（国内免加速）**：[AYai-Codex-Rescue-v0.2.0-win-x64.zip（60.8 MB）](https://aiytw.com/downloads/AYai-Codex-Rescue-v0.2.0-win-x64.zip)
- **官网常见问题入口**：[https://aiytw.com/faq](https://aiytw.com/faq)
- **完整中文图文教程**：[AYai Codex 急救箱排查与下载说明（aiytw.com）](https://aiytw.com/guide/ayai-codex-rescue-yijian-paicha-gongju)
- **GitHub 开源仓库 & Release**：[github.com/yunrongy424-oss/ayai-codex-rescue](https://github.com/yunrongy424-oss/ayai-codex-rescue) · [v0.2.0 Release](https://github.com/yunrongy424-oss/ayai-codex-rescue/releases/tag/v0.2.0)
- **GitHub Pages 项目主页**：[yunrongy424-oss.github.io/ayai-codex-rescue](https://yunrongy424-oss.github.io/ayai-codex-rescue/)

```powershell
Get-FileHash .\AYai-Codex-Rescue-v0.2.0-win-x64.zip -Algorithm SHA256
# 预期 SHA-256:
# 2F4155B26FEE659C47203CEA97662479D7A53FC4213AE79CD87614D5260BFBBA
```

## 二、3 大核心排查模块与隐私边界

1. **端口匹配与双站预检**：读取 Windows 手动代理、环境代理与常见客户端本机监听端口（至多 6 个候选），对 `chatgpt.com` 与 `auth.openai.com` 做双站 HTTPS 预检，双通过才可选，确认后写入并支持撤销。
2. **文件与配置精准隔离**：核查微软商店包、主程序、`app-server` 服务与 `~/.codex/config.toml` 顶层配置错误，不重置聊天、不删除 `auth.json` 与 MCP 配置。
3. **按报错分流 & 加密还原**：明确区分「一直在重新连接」「账户身份验证不可用」「Selected model is at capacity（临时满载）」，首次写入前使用 DPAPI 本地加密保存还原点，支持界面「恢复原始设置」或 `Rollback.cmd` 撤销。

## 三、延伸订阅与排障链接

- [阿杨ai源头官网：ChatGPT Plus / Pro 菲区、埃区、智利区自助代充实时价格](https://aiytw.com/)
- [GPT代充与 ChatGPT代充 2026 购买决策与防坑总指南](https://aiytw.com/guide/gpt-daichong-2026-zizhu-kami-bikeng-zhinan)
- [GPT-6.3 Astra 正式发布深度拆解：3 倍 Work/Codex 用量与 Persistent Mode](https://aiytw.com/guide/gpt-6-3-astra-tibo-dongtai-yuce-yu-dingyue-zhunbei)
- [配套开源工具 codex-clean：清理第三方中转站注入、还原官方 Codex](https://yunrongy424-oss.github.io/codex-clean/)
