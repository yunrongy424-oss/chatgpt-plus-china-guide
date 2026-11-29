# How to Extract the `sso` Cookie on `grok.com` Safely (Without Sharing Your Password)

> **TL;DR**: Passwordless Grok membership redemption (Premium / Super / Ultra) only requires the single **`sso`** cookie value from `https://grok.com` in Chrome or Edge DevTools (`F12` → **Application** → **Cookies** → `https://grok.com` → copy the `Value` of `sso`). **Never share your account password**, and do **not** copy `cf_clearance`, `x-userid`, or `sso-rw`.

---

## 5-Step Extraction Procedure (Desktop Chrome / Edge)

1. Open `https://grok.com` in desktop Chrome or Edge and sign in to the exact account you want upgraded.
2. Press **`F12`** (macOS: **`Cmd + Option + I`**) to open Chrome/Edge DevTools.
3. Click the **Application** tab (if hidden, click the `>>` overflow menu at the top of DevTools).
4. In the left sidebar, expand **Storage → Cookies** and select **`https://grok.com`**.
5. Find the row where **Name** is strictly **`sso`**, double-click its **Value** cell, copy the entire string without leading/trailing spaces, and paste it into the redemption page alongside your CDK code.

---

## Security Boundary Reference

| Field | Required? | Notes |
| :--- | :--- | :--- |
| **`sso`** (under `https://grok.com`) | **Yes** | Identifies the active session for automated plan activation |
| `sso-rw` | No | Different cookie — do not copy |
| `cf_clearance` | No | Cloudflare verification token — not needed |
| `x-userid` | No | Not required |
| Account password / email password | **Never** | Never share passwords with any third-party redemption tool or chat group |

---

## Common Troubleshooting

- **Cannot find `sso` under Cookies**: Confirm you selected `https://grok.com` (not `https://x.com`) and verify you are logged in to `grok.com` before refreshing DevTools.
- **Validation fails after pasting**: Check for accidental spaces, truncated characters, or copying `sso-rw` instead of `sso`.
- **Automated redemption occasionally fails**: Do not place duplicate orders; keep your order ID and contact after-sales support for manual fulfillment or full refund if caused by the provider.

---

## Further Reading & Chinese Guides

- Full Chinese step-by-step guide: [Grok 会员代充 sso Cookie 怎么获取与兑换步骤说明（aiytw.com）](https://aiytw.com/guide/grok-sso-cookie-huoqu-jiaocheng)
- Grok tier comparison (Premium $30 / Super $100 / Ultra $200): [Grok 会员多少钱：Premium、Super、Ultra 怎么比](https://aiytw.com/guide/grok-huiyuan-jiage)
- Grok membership top-up catalog (independent third-party service, not affiliated with xAI): [Grok 会员代充专区](https://aiytw.com/products/grok)
