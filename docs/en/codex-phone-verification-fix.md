# How to Fix ChatGPT Desktop & Codex "Phone number is required" (电话号码是必填项) in 2026

> **TL;DR**: Phone SMS verification is **not always required**. When logging into the ChatGPT desktop app or OpenAI Codex triggers the **"Phone number is required" (电话号码是必填项)** popup, check two steps in order: **(1)** if you plan to subscribe to ChatGPT Plus or Pro, sign in to `chatgpt.com` on the web and complete your subscription *before* opening the desktop client — field testing shows ~90% of upgraded accounts bypass SMS verification completely; **(2)** only if verification still does not skip after topping up (or you stay on Free) without an overseas SIM, avoid public free SMS websites (blacklisted VoIP ranges cause cooldown locks) and use a high-quality one-time US physical-SIM verification CDK (`+1` country code, **SMS** option, not WhatsApp). Once verified, keeping your login device stable rarely triggers a second phone check.

---

## Why Does ChatGPT Desktop / Codex Ask for a Phone Number?

Many users can chat smoothly on `chatgpt.com` in a browser, yet immediately hit **"Phone number is required — Add your phone number to continue"** when opening the macOS/Windows desktop app or authorizing Codex. Typical triggers include:

- **Low trust score on free or newly registered accounts** signing into desktop/developer surfaces for the first time.
- **Unsupported region prefixes**: `+86` (mainland China) is not in OpenAI's SMS verification list.
- **Blacklisted VoIP numbers**: Free public receive-SMS sites recycle the same virtual numbers across hundreds of accounts; OpenAI rejects them or places the account into a rate-limit cooldown.

---

## Comparison of 3 Solutions

| Approach | Best For | Real-World Pass Rate | Key Notes |
| :--- | :--- | :--- | :--- |
| **1. Upgrade to Plus on Web First** | Users already planning to subscribe to Plus | **~90% skip SMS completely** | Activate Plus on `chatgpt.com` first, then sign in to Desktop / Codex |
| **2. One-Time US Physical-SIM SMS Service** | Already on Plus (or Free) without a foreign SIM | **High pass rate (~1 min)** | Select `United States (+1)` + `SMS` (do not choose WhatsApp); replace number if delayed |
| **3. Free Public VoIP SMS Websites** | *Not recommended* | Very low (frequently blocked) | Heavy abuse history; repeated retries trigger temporary account cooldowns |

---

## Step-by-Step Resolution

1. **Check your subscription status first**: If you were about to upgrade to ChatGPT Plus anyway, complete the upgrade in your web browser first, refresh your account, and re-open the desktop client.
2. **Avoid public free SMS pools**: Do not keep clicking "Resend code" on failed VoIP numbers, or OpenAI may lock SMS requests temporarily.
3. **Use a US physical-SIM (`+1`) one-time SMS code**:
   - In the verification popup, choose **`United States (+1)`**.
   - Paste the physical-SIM number and select **`SMS`** (never WhatsApp).
   - Click **Continue**, enter the 6-digit code once received, and desktop/Codex access unlocks immediately.
4. **Prevent repeat verification**: Stay on your primary computer/browser and avoid sharing accounts or rapidly switching across multiple devices. In long-term testing (1+ year), stable single-user devices rarely see a second phone check.

---

## Further Reading & Chinese Reference Guides

- Full Chinese step-by-step guide: [ChatGPT 桌面端登录弹出「电话号码是必填项」怎么办（aiytw.com）](https://aiytw.com/guide/chatgpt-zhuomian-shouji-yanzheng-zenme-guo)
- SMS delivery troubleshooting & number replacement notes: [Codex 手机验证收不到验证码怎么办（aiytw.com）](https://aiytw.com/guide/codex-shouji-yanzheng-shoubudao-ma)
- US physical-SIM one-time Codex SMS verification CDK (independent third-party service, not affiliated with OpenAI): [Codex 手机验证 CDK 专区](https://aiytw.com/products/jiema)
