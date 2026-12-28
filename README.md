# Mirror 酱接入指南

「GitHub 下不动，有没有网盘链接？」

如果你也经常收到这样的反馈，欢迎试试 Mirror 酱！

[Mirror 酱](https://mirrorchyan.com) 是一个为开源应用提供高速下载和自动更新的分发平台。MAA、BetterGI、三月七小助手等[上百款应用](https://mirrorchyan.com/zh/projects)已经接入。

**你负责开发，我们帮你把应用送到用户手上。**

<a name="接入后有什么变化"></a>

## 接入 Mirror 酱有什么好处？

- **下载更快。** 无论是第一次安装，还是后续版本更新，用户都可以通过国内 CDN 高速下载。
- **更新更小。** 几百 MB 的资源包只改了几张图？Mirror 酱会自动生成增量包，用户只需下载有变化的文件。
- **发版更省心。** 你照常在 GitHub 发布 Release，我们自动同步安装包和更新日志。再也不用维护额外的网盘链接了。

## 接入要花钱吗？

**完全免费，而且我们还会和你分享收益。**

原来的 GitHub 免费下载渠道照常保留，用户也可以免费检查更新。如果用户希望获得更好的下载体验，可以自愿订阅 Mirror 酱，一次订阅，所有接入的应用通用。

我们会将部分订阅收入分给项目作者，希望能为你的开源项目补贴一些日常维护开销。

## 接入麻烦吗？

**把 GitHub 仓库地址发来，我们帮你配好自动上传。**

我们会按你的发版方式写好 GitHub Actions 工作流，确认发布包和更新日志都能同步后，给你提一个 PR。

<a name="客户端需要改多少"></a>

- 只想提供高速下载？把项目下载页放进 README 或 Release 就行，不用改客户端。
- 用的是 MXU、MFAAvalonia？我们会在 PR 里一起配好 GUI 自带的更新功能。
- 用的是自研 UI？我们提供 HTTP 接口和请求示例。如果想在应用里检查更新、下载新版，这部分代码需要你来写。遇到问题可以找我们一起调试。

接入后，你的项目还会在 Mirror 酱官网上架。

<a name="联系我们"></a>

### 项目接入 QQ 1751971337

不用担心自己的项目太小众，只要还在持续维护，我们都很乐意聊聊。

## 快速开始

已经收到接入 PR？按这三步[核对发布包、设置上传密钥并合并 PR](./QuickStart.md#收到接入-pr-后)。下次照常发版就好。

自己开发客户端的话，可以从[自研客户端集成指南](./Integration.md)里的示例开始，先查一次版本，再给用户加上「Mirror 酱下载」选项。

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

<a name="用-ai-助手接入"></a>想用 Claude Code、Codex 等 AI 助手接入？把接入 PR 和 [Agent Skill](./.agents/skills/mirrorchyan-integration/SKILL.md) 发给助手，或用 `npx skills add MirrorChyan/docs` 安装 Skill。请勿提供上传 Token 或用户订阅码（CDK）。
