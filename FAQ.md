# 常见问题

[返回首页](./README.md) · [快速开始](./QuickStart.md) · [错误代码表](./ErrorCode.md)

## 接入与使用

### 还没拿到 RID，怎么开始？

把仓库链接和希望分发的 Release 包名发给**项目接入 QQ 1751971337**，见[沟通示例](./QuickStart.md#开始前准备)。我们会分配资源 ID（RID），它可能与仓库名不同。

### 使用通用 GUI，还需要自己写更新器吗？

如果当前版本已支持 Mirror 酱，直接[核对配置并验证更新](./QuickStart.md#通用-gui-项目)即可。支持范围以对应 GUI 版本的文档为准。

### 不填 CDK，也能检查更新吗？

可以。请求时保留 `cdk=`，有新版本时用户仍可从 GitHub 等原有渠道下载。使用 Mirror 酱加速下载才需要有效的订阅码（CDK）。

### 接入费用和合作方式如何确认？

**开发者免费接入。** 我们根据用户订阅情况向开发者提供分成，具体合作方式请联系项目接入 QQ 1751971337。用户订阅方案见 [Mirror 酱官网](https://mirrorchyan.com)。

### 接入后会自动加入官网项目列表吗？

不会。如果希望提供官网下载页，请告诉我们。确认项目名称、简介、链接、支持平台和 Logo 后，我们会把项目加入[应用一览](https://mirrorchyan.com/zh/projects)。你可以把下载页链接放在 README 或 Release 中，方便用户首次安装。

## 上传与多平台发布

### 收到接入 PR 后，需要做什么？

按[这三步](./QuickStart.md#收到接入-pr-后)核对发布包、配置密钥并验证自动同步。自研客户端的[更新功能](./Integration.md)由项目方实现。

### 如何设置仓库的 MirrorChyanUploadToken？

在自己的 GitHub 仓库打开 `Settings` → `Secrets and variables` → `Actions` → `New repository secret`。名称填 `MirrorChyanUploadToken`，值填我们提供的上传 Token。

也可以在项目目录中运行 [GitHub CLI](https://cli.github.com/)，按提示粘贴 Token：

```bash
gh secret set MirrorChyanUploadToken
```

上传 Token 仅供 CI 使用。不要填入用户 CDK，也不要把 Token 写入代码、PR、日志或发给 AI。

### 已有 MIRRORCHYANUPLOADTOKEN，无法再创建 MirrorChyanUploadToken？

GitHub 把 Secret 名称显示为大写，工作流里的 `secrets.MirrorChyanUploadToken` 可以正常读取。无需重复创建。编辑时看不到原值，点击 `Update secret` 会覆盖原值。

### Action 上传成功，但新架构未出现？

- 客户端查不到更新时，对照上传记录核对 RID、系统、架构和通道，按 [404 排查步骤](#返回-404code-8001怎么排查)检查。
- 官网缺少下载选项时，请[联系我们](./README.md#联系我们)更新项目列表，附上新架构的上传记录。

### 同时发布多个 GUI，需要几个 RID？

同时发布 MXU、MFAAvalonia 等多个 GUI 时，每个 GUI 使用独立的 RID。同一平台上需要分别下载的 GUI 版和 CLI 版也要分开。

同一产品按系统或架构区分的包可以共用 RID。例如 Windows x64 的 ZIP 用增量更新，Android arm64 的 APK 用全量更新，可以通过 `os` 和 `arch` 区分。具体映射见接入 PR。

## 版本检查与下载

### 返回 404（code 8001）怎么排查？

404 表示指定条件下没有可用资源。按以下顺序核对：

1. **RID 和发布记录**。对照接入 PR 确认 RID，检查首个版本是否已上传并可用。
2. **系统和架构**。请求的 `os`、`arch` 要与上传配置一致。未区分的参数留空或省略。通用 GUI 还要检查 [`mirrorchyan_multiplatform`](./QuickStart.md#通用-gui-项目)。
3. **发布通道**。默认 `stable` 只查正式版。可临时用 `cdk=` 和 `channel=alpha` 检查[其他通道](./Integration.md#请求参数)是否有包，排查后恢复原通道。

如果不带平台参数能查到很旧的版本，可能是项目改为按平台发布后仍保留了旧的共用包。请以当前上传配置为准。仍查不到时，[联系我们核对上传记录](#提问时需要提供什么)。

### `code == 0`，为什么没有 `url`？

未填写 CDK 或已经是最新版本时，都可能没有下载地址。用 [`version_name` 比较版本](./Integration.md#检查更新流程)，再选择下载源。

### 为什么传了 `current_version`，仍然拿到全量包？

检查本地版本名和上传时是否一致，包括 `v` 前缀。即使版本匹配，也可能没有可用的[增量包](./Incremental.md)。按响应的 `update_type` 安装。APK、EXE 等安装包始终下载全量包，`current_version` 留空。

### 下载链接失效或下载失败怎么办？

链接过期后重新请求版本接口，不要缓存下载地址。其他失败先检查 HTTP 状态和 JSON 中的[错误码](./ErrorCode.md)，保留原有下载入口。每日额度有限，请按[下载说明](./Integration.md#下载与安装)使用单连接。

## 提问时需要提供什么？

开发接入问题联系**项目接入 QQ 1751971337**。用户下载、CDK 等售后问题请加入 **QQ 群 995458883**。

请提供项目地址、RID、客户端版本、本地与目标资源版本、`os` / `arch` / `channel`、HTTP 状态和 `code` / `msg`。上传问题可附上 Action 日志。分享前去掉 CDK、上传 Token、完整请求 URL 和下载链接。
