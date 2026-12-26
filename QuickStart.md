# 快速开始

[返回首页](./README.md) · [收到接入 PR 后](#收到接入-pr-后) · [常见问题](./FAQ.md)

## 开始前准备

在 GitHub 上发布一个带安装包或资源包的 Release，然后联系**项目接入 QQ 1751971337**。发仓库链接就行，不用再发文件。如果有好几个包，告诉我们你想同步哪些就好。

> 想给 `https://github.com/OWNER/REPO` 接入 Mirror 酱。我们用 MXU，想同步 Windows x64 和 macOS arm64 的 ZIP，只发正式版。

我们会分配资源 ID（RID），写好自动上传的 GitHub Actions 工作流，确认发布包和更新日志都能同步后，再给你提 PR。

## 收到接入 PR 后

1. 对照 Release 看看 PR 里选的文件、平台和发布通道对不对。如果同时发布多个 GUI 或安装包，记得[核对每个包的 RID](./FAQ.md#同时发布多个-gui需要几个-rid)。
2. 在自己的仓库[设置上传密钥 `MirrorChyanUploadToken`](./FAQ.md#如何设置仓库的-mirrorchyanuploadtoken)，审阅并合并 PR。
3. 我们会把接入的项目上架到[官网](https://mirrorchyan.com/zh/projects)。确认版本和平台无误后，就可以把页面链接分享给用户。想[修改简介、Logo 或下载选项](./FAQ.md#接入后会自动加入官网项目列表吗)，联系我们即可。

只想提供高速下载，做到这里就可以了。下次照常发版，在仓库的 Actions 页面看看上传和日志同步是否成功。想在应用里更新，接着看[通用 GUI](#通用-gui-项目) 或[自研客户端](#自研客户端)。

## 通用 GUI 项目

[MXU](https://github.com/MaaXYZ/MXU)、[MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia) 已经支持 Mirror 酱。我们会在 PR 里配好 [`interface.json`](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/3.3-ProjectInterfaceV2协议.md)。核对 `mirrorchyan_rid` 时，注意看它对应的是哪个 GUI 的包。

### 第一次接入，手上没有旧版怎么测？

假设 Mirror 酱上已经有 `v1.1.0`。你可以在本地构建一个带新配置的测试版，临时把 GUI 读取的版本号设成 `v1.0.0`。不填订阅码（CDK），点「检查更新」，应该能看到 `v1.1.0`，也能继续使用原来的下载渠道。

**改版本号只用来测更新提示。** 不要发布这个测试版，也不要在它上面安装增量包。要测试下载安装，可以留一份接入后发布的首个正式版。等下一版发布后，在旧版里填入有效 CDK，下载并安装更新。再检查一次，应该不会重复提示。

### 查不到更新时先看哪些配置？

不同 GUI 发送的平台参数有区别。对照接入 PR，看看你用的 GUI 发出的 `os` 和 `arch` 是否与上传时一致。下表链接指向对应版本的源码。

| GUI | 检查更新时会传什么 |
| --- | --- |
| [MXU](https://github.com/MaaXYZ/MXU/blob/99714174dfc6fae4242690c1e90d78614d345dd5/src/services/updateService.ts#L296-L310) | 自动检测系统和架构。把 `mirrorchyan_multiplatform` 设成 `false` 也不会关闭这两个参数 |
| [MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia/blob/0e49a2497178fa7e44d3a260a6583c3b9ee0196e/MFAAvalonia/Helper/Updates/VersionChecker.Versions.cs#L547-L566) | 检查项目资源时，`mirrorchyan_multiplatform` 为 `true` 就同时传系统和架构，否则两个都不传 |

如果上传时只填了系统，GUI 却同时发送系统和架构，请联系我们核对发布包。其他情况见 [404 排查步骤](./FAQ.md#返回-404code-8001怎么排查)。[MaaFwApp](https://github.com/Aliothmoon/MaaFwApp/blob/main/INTEGRATION.md) 等 APK 项目按对应 GUI 的说明验证整包更新。

## 自研客户端

复制接入 PR 里的请求链接，清空订阅码（保留 `cdk=`），在浏览器中打开。

也可以参考这个 Windows x64 示例。把 `YOUR_RID` 换成自己的 RID，系统、架构和通道按 PR 填写。

```http
GET https://mirrorchyan.com/api/resources/YOUR_RID/latest?current_version=&cdk=&os=win&arch=x64
```

假设本地是 `v1.0.0`，最新版本是 `v1.1.0`。返回结果如下（省略部分字段）：

```json
{
  "code": 0,
  "data": {
    "version_name": "v1.1.0",
    "release_note": "新增深色模式"
  }
}
```

这时应用应该提示「发现新版本 v1.1.0」。没填 CDK，所以响应里没有 `url`，可以显示「从 GitHub 下载」。

接下来参考[检查更新的代码示例](./Integration.md#代码示例)，把检查更新和下载入口加到应用里。流程测试 CDK 可以用来调试接口，但[不能实际下载](./ErrorCode.md#业务逻辑错误码)。
