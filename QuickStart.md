# 快速开始

[返回首页](./README.md) · [客户端集成](./Integration.md) · [常见问题](./FAQ.md)

## 开始前准备

准备一个带实际发布包的 GitHub Release，联系项目接入 **QQ 1751971337**。例如：

> 想给 `https://github.com/OWNER/REPO` 接入 Mirror 酱。我们用 MXU，希望同步 Windows x64 和 macOS arm64 的 ZIP，只发正式版。

如果只想先提供下载，可以告诉我们要开通[官网下载页](./FAQ.md#接入后会自动加入官网项目列表吗)。只有用户本地保留 Git 仓库、按分支更新源码的项目才需要考虑 [Git Pack](./GitPack.md)。

我们会分配资源 ID（RID），适配发布流程，实际运行上传和更新日志同步工作流后提交 PR。你无需先写 CI 或手动上传首个包。

## 收到接入 PR 后

1. 对照 Release，确认 PR 选对了文件、系统、架构和发布通道。多个 GUI 的包要[分别核对 RID](./FAQ.md#同时发布多个-gui需要几个-rid)。
2. 在自己的仓库[设置上传密钥 `MirrorChyanUploadToken`](./FAQ.md#如何设置仓库的-mirrorchyanuploadtoken)，审阅并合并 PR。密钥只给 CI 使用，不要放进客户端。
3. 下次照常发版，按 PR 里的触发条件检查 GitHub Actions 中的上传和更新日志同步结果。

接下来按客户端类型选择一节。只提供下载的项目，请在下载页核对版本、平台并测试下载。

## 通用 GUI 项目

[MXU](https://github.com/MaaXYZ/MXU)、[MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia) 等已内置更新功能。我们会在 PR 中补充适用的配置，你只需核对并在 GUI 里验证。

- 使用 [`interface.json`](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/3.3-ProjectInterfaceV2协议.md) 时，`mirrorchyan_rid` 填对应的 RID。上传指定了系统或架构时，`mirrorchyan_multiplatform` 设为 `true`，两者都未指定时设为 `false`。遇到 404 请[核对平台参数](./FAQ.md#返回-404code-8001怎么排查)。
- 确认 GUI 读取的版本号与该版本上传时的名称一致。[MaaFwApp](https://github.com/Aliothmoon/MaaFwApp/blob/main/INTEGRATION.md) 等 APK 项目按对应版本的文档验证完整安装包更新。

在旧版本中验证以下行为：

1. 不填订阅码（CDK）也能看到新版本，仍可选择原有下载渠道。
2. 填入有效 CDK 后能下载并更新，再次检查不重复提示同一版本。
3. 断网时保留原有更新入口。

## 自研客户端

### 先查版本

复制接入 PR 或交付说明中的 URL，清空订阅码（保留 `cdk=`），在浏览器中打开。

例如，按 Windows x64 分发的包可以这样请求。请将 `YOUR_RID` 换成分配给你的 RID，平台和通道参数以接入 PR 为准。

```http
GET https://mirrorchyan.com/api/resources/YOUR_RID/latest?current_version=&cdk=&os=win&arch=x64
```

请求成功后，核对 `data.version_name` 是否与目标版本一致。以下是省略部分字段的示例：

```json
{
  "code": 0,
  "data": {
    "version_name": "v1.1.0",
    "release_note": "新增深色模式"
  }
}
```

**此时没有 `url` 是正常的。** 是否有更新取决于版本比较。遇到 HTTP 404 / `code 8001`，先[核对发布包和请求参数](./FAQ.md#返回-404code-8001怎么排查)。其他错误见[错误代码表](./ErrorCode.md)。

### 加上下载入口

每次检查只请求一次 `/latest`。用户填了 CDK 就随请求传入，没填就传 `cdk=`。发现新版本时，如果响应中有 `data.url`，就用它[单连接下载](./Integration.md#下载与安装)，否则使用 GitHub 等原有下载源。

用真实旧版本和适用于该资源的有效 CDK 验证下载。流程测试 CDK 不能实际下载。要在应用内自动安装，请继续看[下载校验与安装](./Integration.md#下载与安装)和[上线前验收](./Integration.md#上线前验收)。
