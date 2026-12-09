# Session Lab 公开落地页 & 隐私政策站（GitHub Pages 部署指南）

本目录仅包含纯静态前端文件（**不含任何扩展源码或私钥**），用于免费托管到 GitHub Pages，同时满足三大用途：
1. 为 **Chrome Web Store 审核**提供公网 HTTPS `Privacy Policy URL`（`/privacy.html`）和 `Homepage URL`；
2. 作为扩展内 `extension/license.js` 的 **`LICENSE_CONFIG.checkoutUrl`**（指向 `https://mactawishhui.github.io/session-lab-site/#pricing`），从而**同时承接海外美元（Creem）+ 国内人民币（面包多）双通道买断**，以后改价、换收款链接、加团队包都**不用重新提交 Chrome 商店审核**；
3. 作为 Hacker News / Reddit / V2EX / 掘金 首发帖的官方着陆页。

## 3 分钟免费上线步骤

1. 在 GitHub 新建一个 **Public** 仓库（例如 `session-lab-site` 或 `session-lab`，与私有源码仓库 `SessionLab` 彻底隔离）。
2. 将本 `site/` 目录内全部文件推到该仓库 `main` 分支根目录：
   - `index.html`
   - `privacy.html`
   - `assets/icon-128.png`
3. 打开仓库 `Settings → Pages → Build and deployment → Source: Deploy from a branch (main / root)`，等待 ~1 分钟生效：
   - **首页与定价页**：`https://mactawishhui.github.io/session-lab-site/`
   - **扩展内购买跳转地址**：`https://mactawishhui.github.io/session-lab-site/#pricing`
   - **隐私政策页（填进 Chrome 商店）**：`https://mactawishhui.github.io/session-lab-site/privacy.html`
4. 在 `index.html` 底部的 `CONFIG` 对象里填入你的真实链接（Chrome 商店链接、面包多链接、Creem 链接、支持邮箱）并 `git push` 即可生效。
