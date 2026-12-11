# 快速开始

[返回首页](./README.md) · [客户端集成](./Integration.md) · [常见问题](./FAQ.md)

先把仓库地址发给我们，我们会适配发布流程、验证上传并提交接入 PR。你确认分发内容、配置仓库 Token 并合并 PR 后，再按项目类型验证客户端更新。

## 开始前准备

联系**项目接入 QQ：1751971337**，提供 GitHub 仓库地址，以及希望分发的 Release 包。还没有 Release 时，先发布一个带实际产物的版本，方便我们适配。

| 环节 | 我们会做什么 | 你需要配合什么 |
| --- | --- | --- |
| 确认分发内容 | 分析发布包，确认 RID、系统 / 架构及包型划分 | 确认要分发哪些包，有多个 GUI 或安装包时一并说明 |
| 适配发布流程 | 配置更新包上传、更新日志同步及触发方式，补充适用的 GUI 配置 | 说明现有发版方式和需要保留的行为 |
| 验证并交付 | 实际运行上传与日志同步工作流验证，提交接入 PR，并提供请求 URL 示例 | 审阅 PR，在自己的仓库配置上传 Token 并合并 |
| 验证客户端 | 提供对应的接入说明 | 使用 GUI 内置更新功能，或为自研客户端接入 API |

RID 和上传配置由我们随接入方案提供，无需自己猜测资源 ID、编写上传工作流或手动上传首个包。

## 收到接入 PR 后

1. 确认 PR 中选择的发布包、平台和更新通道符合项目需要。
2. 在**你自己的项目仓库**中[设置 `MirrorChyanUploadToken`](./FAQ.md#如何设置仓库的-mirrorchyanuploadtoken)，然后审阅并合并 PR。
3. 后续照常发布版本，按 PR 约定自动上传更新包、同步更新日志。客户端验证按下面两条路径进行。

上传 Token 仅用于 CI，用户 CDK 用于下载，二者不能混用。**检查版本不需要 CDK**；验证实际下载时，使用适用于该资源的有效 CDK。接入时提供的流程测试 CDK 不支持实际下载。

## 通用 GUI 项目

适用于使用已支持 Mirror酱 的 [MXU](https://github.com/MistEO/MXU)、[MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia) 等通用 GUI 的项目，无需重复实现 CDK 设置、版本检查和下载安装。

我们会在接入 PR 中补充适用的 GUI 配置，例如 `interface.json` 中的 `mirrorchyan_rid` 和平台选项。你按 PR 说明确认配置即可，发版时保持 GUI 使用的版本号与上传版本一致。

各 GUI 的配置入口、版本来源和更新方式可能不同。`interface.json` 字段可查阅 [ProjectInterface V2 协议](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/3.3-ProjectInterfaceV2协议.md)；MaaFwApp 等 APK 项目还需结合[对应 GUI 的接入文档](https://github.com/Aliothmoon/MaaFwApp/blob/main/INTEGRATION.md)和实际使用版本确认，不能直接套用桌面 ZIP 资源包的更新方式。

配置后，在 GUI 中检查以下行为：

1. 使用一个真实的旧版本检查更新，能看到目标版本。
2. 使用适用的有效 CDK，能下载并完成更新。
3. 更新后再次检查，不重复提示同一版本。
4. 不填 CDK 或网络失败时，现有更新入口仍可使用。

返回 404 时，先对照接入 PR 核对平台配置；使用 `mirrorchyan_multiplatform` 的 GUI 还需检查这一字段，见[排查步骤](./FAQ.md#返回-404code-8001怎么排查)。

同时发布多个 GUI 或不同包型时，我们会按用途规划独立 RID，见[多 GUI 发布](./FAQ.md#同时发布多个-gui需要几个-rid)。

无需再实现下面的自研客户端流程。

## 自研客户端

### 1. 发起第一次请求

我们会在接入 PR 或交付说明中提供适合你项目的请求 URL 示例。直接复制示例 URL 到浏览器打开，或使用 `curl` 请求即可。

RID、系统、架构和通道参数以交付示例为准。每次检查更新只调用一次 `/latest`，已填写 CDK 时传入其值，未填写时传 `cdk=`。从同一响应读取 `data.version_name` 和可用的 `data.url`；需要更新时，直接使用返回的地址下载。需要了解参数含义时，再查看[请求参数说明](./Integration.md#请求参数)。

### 2. 确认请求成功

成功响应的主要字段示例（为便于阅读省略其他字段，实际版本号和日志以你的项目为准）：

```json
{
  "code": 0,
  "msg": "current resource latest version is v1.1.0",
  "data": {
    "version_name": "v1.1.0",
    "release_note": "新增功能与修复说明"
  }
}
```

| 看到的结果 | 下一步 |
| --- | --- |
| `code` 为 `0`，且有 `data.version_name` | 版本检查已跑通，与项目实际发布版本核对 |
| 没有 `url` | 未填写 CDK 时属于预期行为，不影响检查版本 |
| HTTP 404，`code` 为 `8001` | 核对 RID、首个包是否可用、平台及通道，见[排查步骤](./FAQ.md#返回-404code-8001怎么排查) |
| 其他错误或网络失败 | 查看[错误代码表](./ErrorCode.md)，记录不含密钥的请求参数 |

### 3. 接入应用并验证下载

第一次请求成功后，按[客户端集成](./Integration.md)完成 CDK 设置、版本比较、下载校验和更新安装。使用真实旧版本及适用的有效 CDK 验证下载，不要把 CDK 写进示例代码或提交到仓库。

先跑通更新流程，再按需添加[来源统计](./README.md#来源统计)。上线前完成[验收清单](./Integration.md#上线前验收)，后续发版使用官方提供的上传方案。
