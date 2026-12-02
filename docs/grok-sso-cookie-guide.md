# Grok `sso` Cookie 提取步骤与三端权益排查手册

> 摘要：无密码兑换 Grok 会员（Premium / Super / Ultra）时，只需要从电脑端浏览器提取 `https://grok.com` 域名下名为 `sso` 的单条 Cookie 值——**不需要账号密码，也不需要 `cf_clearance`、`x-userid` 或 `sso-rw`**。

---

## 一、电脑端 Chrome / Edge 提取 5 步走

1. 在电脑 Chrome 或 Edge 浏览器打开 `https://grok.com` 并登录目标账号；
2. 按 **`F12`**（Mac 按 **`Cmd + Option + I`**）打开开发者工具；
3. 切到顶部 **Application（应用）** 面板；
4. 左侧展开 **Cookies → `https://grok.com`**（注意不要点成 `https://x.com`）；
5. 找到 Name 精确等于 **`sso`** 的行，双击 Value 列完整复制（去掉首尾空格）。

---

## 二、字段安全边界核对

| 字段名 | 是否需要 | 说明 |
| :--- | :--- | :--- |
| **`sso`（`grok.com` 域下）** | **需要** | 用于核对当前登录会话并提交订阅激活 |
| `sso-rw` | 不需要 | 名称相近，勿误复制 |
| `cf_clearance` | 不需要 | Cloudflare 防护字段，无需提供 |
| `x-userid` | 不需要 | 无需提交 |
| 账号密码 / 邮箱密码 | **绝不提供** | 任何时候都不要把密码发给第三方或群聊 |

---

## 三、三档参考与高频排错

- **三档官方参考**：Premium（30 美元档）、Super（100 美元档）、Ultra（200 美元档），开通后按对应权益同步覆盖 **X、Grok、Cursor** 三个平台。
- **找不到 `sso`**：确认已在 `grok.com` 完成登录，刷新页面后重新展开 Cookies 列表。
- **提交报错或自动充值失败**：先核对是否错复制了 `sso-rw`，确认无误但自动化充值偶尔失败时，保留订单号联系售后人工处理，切勿重复下单。

## 延伸图文参考

- 完整图文说明：[Grok 会员代充 sso Cookie 怎么获取与兑换步骤说明（aiytw.com）](https://aiytw.com/guide/grok-sso-cookie-huoqu-jiaocheng)
- 选档与价格对照：[Grok 会员多少钱：Premium、Super、Ultra 怎么比](https://aiytw.com/guide/grok-huiyuan-jiage)
- 商品规格与交付说明（独立第三方服务，非 xAI 官方）：[Grok 会员代充专区](https://aiytw.com/products/grok)

