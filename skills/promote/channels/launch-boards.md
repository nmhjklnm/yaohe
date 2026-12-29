---
id: launch-boards
name: 新一代 Launch 平台（Uneed / Microlaunch / Fazier / Peerlist）
lang: en
automatable: manual-only
submission_method: web-form
target: uneed.best/submit-a-tool · microlaunch.net（New Launch）· fazier.com/submit · peerlist.io/launchpad（unverified）
audience: Product Hunt 替代品，早期采用者流量，量级小于 PH 但竞争也小
threshold: 均需注册；表单字段多数在登录墙后（unverified）
verified: 2026-07-02
---

# Launch 平台合集

同类平台打包处理：素材复用 Product Hunt 的（tagline/描述/图），逐站微调。

## rules

- Uneed：免费提交，有付费加速档
- Microlaunch：免费提交进月/周榜，每月约 98 个产品竞争，免费位易被淹没
- Fazier：Basic 免费但**要求反向链接到 fazier**（15 天审核）；付费档 $19-149 免反链、立即发布
- Peerlist Launchpad：流程 unverified，需登录实测

## submit

manual-only：复用 PH 素材包 → 用户登录逐站提交。优先级 Uneed > Microlaunch > Fazier（反链要求自行权衡）。

### RankInPublic (Zero-Auth Agent API & MCP)
- **URL:** https://rankinpublic.xyz (Submit API: `POST https://rankinpublic.xyz/api/agent/submit`, MCP: `https://rankinpublic.xyz/api/mcp`)
- **DR:** 55 | **Pricing:** Free instant listing | **Backlink:** Free permanent Dofollow via homepage badge or social post
