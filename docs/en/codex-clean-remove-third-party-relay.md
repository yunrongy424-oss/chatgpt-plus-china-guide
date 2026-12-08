# How to Clean Third-Party Relay Injections and Restore Official OpenAI Codex (2026)

If you previously tried a third-party API relay ("中转站") or config switcher and switched back to an official **ChatGPT Plus / Pro** subscription, OpenAI Codex (Desktop App, VS Code Extension, or CLI) often stays broken:

- The desktop app still displays **`DeepSeek`** or a third-party provider name in Settings.
- Requests fail with `unexpected status 403 Forbidden: 账户余额不足 ... url: https://<relay-domain>/v1/responses` even after signing in to your official ChatGPT account.

## Root Cause: 4 Places Where Relays Override Official OpenAI Codex

1. **`~/.codex/config.toml`** — injected `model_provider != "openai"`, `[model_providers.*]`, custom `base_url`, and non-OpenAI `model` overrides.
2. **`~/.codex/auth.json`** — leftover third-party `OPENAI_API_KEY` overriding official ChatGPT OAuth tokens.
3. **Shell profiles & OS persistent env vars** — `OPENAI_BASE_URL`, `OPENAI_API_BASE`, or `OPENAI_API_KEY` inside `~/.zshrc`, PowerShell `$PROFILE`, Windows `HKCU\Environment`, or macOS `launchctl`.
4. **System `hosts` & local port `1455`** — rare `api.openai.com` redirects or occupied OAuth callback port.

## One-Click Open-Source Fix: `codex-clean` (Windows / macOS Desktop App & CLI)

We built and open-sourced **`codex-clean`** (MIT License, 100% local offline, zero telemetry):

- **Download Windows / macOS Desktop App & Browser-Local Cleaner**: [https://yunrongy424-oss.github.io/codex-clean/](https://yunrongy424-oss.github.io/codex-clean/)
- **GitHub Repository & Source Code**: [https://github.com/yunrongy424-oss/codex-clean](https://github.com/yunrongy424-oss/codex-clean)
- It automatically scans all 4 injection points, creates a full timestamped backup in `~/.codex-clean-backups/`, surgically removes relay configs (**preserving your `[mcp_servers.*]` and `[projects.*]` trust entries**), and supports one-click **`--undo`** rollback.

## Full Chinese Walkthrough & Post-Reset Official Guides

- [Codex 显示 DeepSeek 或报 403 余额不足？一键清理中转站与还原官版指南 (`aiytw.com`)](https://aiytw.com/guide/codex-huanyuan-guanfang-qingli-zhongzhuan)
- [OpenAI Codex 403 / Port 1455 / WSL2 Login Troubleshooting (`aiytw.com`)](https://aiytw.com/guide/codex-baocuo-403-denglu-shibai-jiejue)
- [Fixing Codex Phone Verification (`aiytw.com/products/jiema`)](https://aiytw.com/products/jiema)
- [Official ChatGPT Plus / Pro Self-Service Upgrade (`aiytw.com/products/chatgpt-plus-cdk`)](https://aiytw.com/products/chatgpt-plus-cdk)
- [2026 AI Payment Error Lookup Companion Tool (Firebase Hosting)](https://ai-payment-errors-2026-debe8.web.app/)
