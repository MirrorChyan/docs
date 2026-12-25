# 快速开始

[返回首页](./README.md) · [常见问题](./FAQ.md)

## 开始前准备

先发布一个带实际安装包或资源包的 GitHub Release。把仓库地址和要分发的包发给**项目接入 QQ 1751971337**，例如：

> 想给 `https://github.com/OWNER/REPO` 接入 Mirror 酱。我们用 MXU，希望同步 Windows x64 和 macOS arm64 的 ZIP，只发正式版。

我们会分配资源 ID（RID），适配现有发布流程，验证上传和更新日志同步后提交 PR。你无需自己写工作流或手动上传首个包。

## 收到接入 PR 后

1. **核对包名和平台**。对照 Release 确认 PR 选择的文件、系统、架构和通道。多个 GUI 或包型请核对 [RID 对应关系](./FAQ.md#同时发布多个-gui需要几个-rid)。
2. **配置密钥，审阅并合并 PR**。在自己的仓库[设置 `MirrorChyanUploadToken`](./FAQ.md#如何设置仓库的-mirrorchyanuploadtoken)。这个密钥只给 CI 使用。
3. **验证分发**。用已上传的版本按下方对应路径验证。下次照常发版，按 PR 的触发条件，在 GitHub Actions 中确认上传和日志同步都成功。

接入后，所有项目都会上架 Mirror 酱官网。请在项目下载页核对版本和平台，测试下载后即可分享页面链接。需要[修改项目简介、Logo 等信息](./FAQ.md#接入后会自动加入官网项目列表吗)时，联系我们即可。

## 通用 GUI 项目

[MXU](https://github.com/MaaXYZ/MXU)、[MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia) 等已内置更新功能。先核对 PR 中的配置，再用一个带这些配置的旧版本实际更新。

| 检查项 | 预期结果 |
| --- | --- |
| [`interface.json`](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/3.3-ProjectInterfaceV2协议.md)（适用时） | `mirrorchyan_rid` 对应该 GUI 的包。上传指定了系统或架构时 `mirrorchyan_multiplatform` 为 `true`，两者都为空时为 `false` |
| 版本号 | GUI 读取的本地版本与这个包上传时的版本名一致 |
| 留空订阅码（CDK） | 能看到新版本，原有下载渠道仍可用 |
| 填写有效 CDK | 能下载并更新，再次检查不重复提示同一版本 |
| 网络失败 | 保留原有更新入口 |

[MaaFwApp](https://github.com/Aliothmoon/MaaFwApp/blob/main/INTEGRATION.md) 等 APK 项目按对应 GUI 的说明验证完整安装包更新。遇到 404 请[核对平台和通道](./FAQ.md#返回-404code-8001怎么排查)。

## 自研客户端

复制接入 PR 或交付说明里的请求 URL，清空订阅码（保留 `cdk=`），在浏览器中打开。

下例适用于 Windows x64。将 `YOUR_RID` 换成分配给你的 RID，系统、架构和通道以接入 PR 为准。

```http
GET https://mirrorchyan.com/api/resources/YOUR_RID/latest?current_version=&cdk=&os=win&arch=x64
```

例如，当前版本为 `v1.0.0`，已发布 `v1.1.0`，成功响应的主要字段如下。

```json
{
  "code": 0,
  "data": {
    "version_name": "v1.1.0",
    "release_note": "新增深色模式"
  }
}
```

此时应提示 **发现新版本 v1.1.0**。因为没填 CDK，响应里没有 `url`，可以显示「从 GitHub 下载」。

接下来按[客户端集成指南](./Integration.md)加入 CDK 输入框和下载入口。验证真实下载需要适用于该资源的有效 CDK，[流程测试 CDK](./ErrorCode.md#业务逻辑错误码) 只能用于联调。
