# Mirror 酱接入指南

[Mirror 酱](https://mirrorchyan.com) 是面向开源应用的分发平台，提供高速下载、版本检查和增量更新。[MAA](https://mirrorchyan.com/zh/projects?rid=MAA)、[BetterGI](https://mirrorchyan.com/zh/projects?rid=BGI)、[三月七小助手](https://mirrorchyan.com/zh/projects?rid=March7thAssistant) 等[上百款应用](https://mirrorchyan.com/zh/projects)已经接入。

- **高速下载**。用户从 GitHub 下载安装包太慢或经常中断时，可以直接从 Mirror 酱的 CDN 下载。
- **增量更新**。几百 MB 的资源包只改了几张图？有了[增量包](./Incremental.md)，用户只需下载改动的文件。
- **自动同步**。你照常在 GitHub 发版，Mirror 酱会同步发布包和更新日志，不用再传一份。
- **免费接入，收益共享**。用户自愿订阅加速服务，我们会把[部分订阅收入分给开发者](./FAQ.md#接入费用和合作方式如何确认)。

原来的 GitHub 免费下载渠道可以照常保留。没有订阅码（CDK）的用户也能免费检查更新。

## 联系我们

把 GitHub 仓库地址发给我们就好。**项目接入 QQ 1751971337**

我们会按你的发版方式配好自动上传，测试通过后给你提 PR。你[核对发布包、设置上传密钥并合并 PR](./QuickStart.md#收到接入-pr-后) 后，下次发版就能自动同步了。

接入后，项目都会[上架官网](./FAQ.md#接入后会自动加入官网项目列表吗)。想改项目简介、Logo 或下载选项，随时联系我们。

下载或使用 CDK 时遇到问题？请加入**用户售后 QQ 群 995458883**。

## 客户端需要改多少？

| 你的项目 | 需要做什么 |
| --- | --- |
| 只想提供高速下载 | 把项目下载页链接放到 README 或 Release 即可，无需改客户端 |
| 发布 iOS 应用 | [同步 IPA，提供订阅源](./iOS.md)，用户可以在 AltStore、SideStore 或 Feather 里更新 |
| 使用 MXU、MFAAvalonia 等已支持的 GUI | [核对配置，试一次更新](./QuickStart.md#通用-gui-项目)，无需另写更新器 |
| 自己开发客户端 | [先查一次版本](./QuickStart.md#自研客户端)，在现有界面加上下载入口，再按需接入[自动安装](./Integration.md#下载与安装) |

## 用 AI 助手接入

收到 PR 后，把 PR 和 [Agent Skill](./.agents/skills/mirrorchyan-integration/SKILL.md) 的链接发给 Claude Code、Codex 等助手，告诉它你想加哪些功能。请勿提供上传 Token 或用户 CDK。

也可以用下面的命令安装 Skill：

```bash
npx skills add MirrorChyan/docs
```

## 开发参考

[快速开始](./QuickStart.md) · [客户端集成](./Integration.md) · [完整 API](https://apifox.com/apidoc/shared-ffdc8453-597d-4ba6-bd3c-5e375c10c789/253583257e0) · [iOS 订阅源](./iOS.md) · [Git Pack 源码更新](./GitPack.md) · [来源统计](./Integration.md#来源统计) · [常见问题](./FAQ.md) · [错误代码表](./ErrorCode.md)
