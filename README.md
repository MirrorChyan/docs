# Mirror 酱接入指南

「GitHub 下不动，有没有别的下载地址？」

[Mirror 酱](https://mirrorchyan.com) 为开源应用提供国内高速下载和增量更新。下次再收到这样的反馈，你可以直接把项目的下载页发给用户。

MAA、BetterGI、三月七小助手等[上百款应用](https://mirrorchyan.com/zh/projects)已经接入。

## 接入后有什么变化？

- **第一次安装就能用。** 把下载页放在 README 或 Release 里，新用户就能按平台选择安装包，从 Mirror 酱的 CDN 高速下载。
- **小改动也能轻松更新。** 几百 MB 的资源包只换了几张图？有了增量包，用户只需下载改动的文件。
- **你照常在 GitHub 发版。** Mirror 酱会自动同步发布包和更新日志，不用再往网盘传一份，也不用每次发版都换下载链接。

**开发者免费接入，还能获得订阅分成。** 用户可以继续从 GitHub 免费下载，也能免费检查更新。愿意为加速服务付费的用户可以订阅 Mirror 酱，我们会把部分订阅收入分给项目作者，补贴日常维护开销。

## 联系我们

把 GitHub 仓库地址发给**项目接入 QQ 1751971337** 就好。持续维护的小众项目也欢迎来聊聊。

我们会根据你的发版方式配好自动上传，测试通过后给你提 PR。接入的项目都会上架官网，我们会把项目下载页发给你。

**已经收到 PR？** 跟着[快速开始](./QuickStart.md)核对发布包、设置上传密钥，再合并 PR 就可以了。

## 客户端需要改多少？

- **只想提供高速下载**，把项目下载页分享给用户就行，一行客户端代码也不用改。
- **使用 MXU、MFAAvalonia**，我们会在 PR 里一起配好更新。用 GUI 自带的「检查更新」试一次就好。
- **自己开发客户端**，可以先在「从 GitHub 下载」旁边加个「Mirror 酱下载」。[自研客户端集成指南](./Integration.md)里有可运行的示例，自动安装可以以后再做。

## 用 AI 助手接入

把接入 PR 和 [Agent Skill](./.agents/skills/mirrorchyan-integration/SKILL.md) 发给 Claude Code、Codex 等助手，告诉它你想加哪些功能。请勿提供上传 Token 或用户订阅码（CDK）。

也可以用下面的命令安装 Skill。

```bash
npx skills add MirrorChyan/docs
```

## 开发参考

| 你想做什么 | 参考文档 |
| --- | --- |
| 给压缩包做增量安装，处理删除和回滚 | [增量更新](./Incremental.md) |
| 让用户在 AltStore 等工具里订阅应用 | [iOS 订阅源](./iOS.md) |
| 更新用户电脑上的 Git 仓库 | [Git Pack 源码更新](./GitPack.md) |
| 了解用户从哪个客户端或入口访问、付费 | [来源统计](./Integration.md#来源统计) |
| 排查上传、选包或下载问题 | [常见问题](./FAQ.md) |
| 根据接口返回的 `code` 提示用户 | [错误代码表](./ErrorCode.md) |
| 查接口字段和请求格式 | [完整 API](https://apifox.com/apidoc/shared-ffdc8453-597d-4ba6-bd3c-5e375c10c789/253583257e0) |

下载或使用 CDK 时遇到问题？请加入**用户售后 QQ 群 995458883**。
