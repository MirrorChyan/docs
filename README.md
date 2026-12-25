# Mirror 酱开发者接入指南

照常在 GitHub 发版，给用户多一个高速下载入口。Mirror 酱自动同步发布包和更新日志，你不用再手动上传一份。

- **开发者免费接入**，还能获得[订阅分成](./FAQ.md#接入费用和合作方式如何确认)，支持项目持续维护。
- **用户自由选择下载源**。检查更新和从 GitHub 下载仍然免费，使用 Mirror 酱的 CDN 加速下载才需要订阅码（CDK）。
- **小更新不必重下整包**。比如只换了几张图片，Mirror 酱可以为 ZIP 资源生成[增量包](./Incremental.md)，用户只需下载这几张图。

[MAA](https://mirrorchyan.com/zh/projects?rid=MAA)、[BetterGI](https://mirrorchyan.com/zh/projects?rid=BGI) 等[上百款应用](https://mirrorchyan.com/zh/projects)已经接入。

## 联系我们

把 GitHub 仓库地址和要分发的 Release 包名发给**项目接入 QQ 1751971337**。我们会适配你的发布流程，验证自动上传后提交 PR。

[快速开始](./QuickStart.md) · [已收到接入 PR](./QuickStart.md#收到接入-pr-后) · 用户售后 QQ 群 995458883

## 客户端需要改多少？

| 你的项目 | 接入方式 |
| --- | --- |
| 只想提供高速下载 | 接入后项目会[上架官网](./FAQ.md#接入后会自动加入官网项目列表吗)。把项目下载页链接放到 README 或 Release 即可，无需改客户端 |
| 使用 MXU、MFAAvalonia 等已支持的 GUI | [核对配置并验证更新](./QuickStart.md#通用-gui-项目)，无需另写更新器 |
| 自研客户端 | [用一次请求查版本](./QuickStart.md#自研客户端)，在现有界面加上下载入口，再按需接入[自动安装](./Integration.md#下载与安装) |

## 开发参考

[客户端集成](./Integration.md) · [完整 API](https://apifox.com/apidoc/shared-ffdc8453-597d-4ba6-bd3c-5e375c10c789/253583257e0) · [Git Pack 源码更新](./GitPack.md) · [来源统计](./Integration.md#来源统计) · [常见问题](./FAQ.md) · [错误代码表](./ErrorCode.md)

## AI 接入

把接入 PR 和 [Agent Skill](./.agents/skills/mirrorchyan-integration/SKILL.md) 的链接发给 Claude Code、Codex 等助手，说明你希望改哪些功能。请勿提供上传 Token 或用户 CDK。

也可以直接安装 Skill：

```bash
npx skills add MirrorChyan/docs
```
