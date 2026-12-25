# 常见问题

[接入与使用](#接入与使用) · [上传与多平台发布](#上传与多平台发布) · [版本检查与下载](#版本检查与下载) · [反馈问题](#提问时需要提供什么)

## 接入与使用

### 接入费用和合作方式如何确认？

开发者免费接入。我们根据用户订阅情况向开发者提供分成，具体合作方式请联系[项目接入](./README.md#联系我们)。用户订阅方案见 [Mirror 酱官网](https://mirrorchyan.com)。

### 还没拿到 RID，怎么开始？

按[首次联系示例](./QuickStart.md#开始前准备)发来仓库地址和包名即可。我们会分配资源 ID（RID），它可能与仓库名不同。

### 接入后会自动加入官网项目列表吗？

会。所有接入项目都会上架官网的[应用一览](https://mirrorchyan.com/zh/projects)，无需单独申请。分享时请使用项目下载页链接，文件直链会过期。

如需修改项目名称、简介、Logo、项目链接或支持平台，请将项目下载页链接和要更新的内容发给**项目接入 QQ 1751971337**。

## 上传与多平台发布

### 如何设置仓库的 MirrorChyanUploadToken？

在自己的 GitHub 仓库打开 `Settings` → `Secrets and variables` → `Actions` → `New repository secret`。名称填 `MirrorChyanUploadToken`，值填我们提供的上传 Token。

也可以在项目目录中运行 [GitHub CLI](https://cli.github.com/)，按提示粘贴 Token：

```bash
gh secret set MirrorChyanUploadToken
```

上传 Token 只给 CI 使用，不能用用户 CDK 代替。不要把 Token 写入代码、PR、日志或发给 AI。

### 已有 MIRRORCHYANUPLOADTOKEN，无法再创建 MirrorChyanUploadToken？

GitHub 把 Secret 名称显示为大写，工作流里的 `secrets.MirrorChyanUploadToken` 可以正常读取。无需重复创建。编辑时看不到原值，点击 `Update secret` 会覆盖原值。

### 同时发布多个 GUI，需要几个 RID？

先看客户端能否用系统或架构选中唯一的包，最终映射以接入 PR 为准。

| 发布内容 | RID 分配 |
| --- | --- |
| 同一项目的 MXU 版和 MFAAvalonia 版 | 分开，避免不同 GUI 互相覆盖 |
| 同一平台、同一通道下分别提供 ZIP 和 EXE，或 GUI 和 CLI | 分开，客户端无法靠文件扩展名选包 |
| 同一产品的 Windows x64 ZIP 和 Android arm64 APK | 可以共用，系统或架构足以区分。各平台可分别用增量和全量更新 |

### Action 上传成功，但新架构未出现？

- **客户端查不到版本**。先按[下方步骤](#返回-404code-8001怎么排查)核对。若参数匹配仍然报错，附上上传记录，请我们核查该平台的资源配置。
- **官网缺少下载选项**。请[联系我们](./README.md#联系我们)更新项目列表，附上新架构的上传记录。

## 版本检查与下载

### 返回 404（code 8001）怎么排查？

8001 表示当前条件下没有可用资源。先对照接入 PR 和上传记录，依次检查：

1. **RID 和版本**。是否使用了目标包的 RID？是否已有成功上传且可用的版本？
2. **系统和架构**。`os`、`arch` 与上传配置是否一致？未区分的参数留空或省略。通用 GUI 还要核对 [`mirrorchyan_multiplatform`](./QuickStart.md#通用-gui-项目)。
3. **发布通道**。默认 `stable` 只查正式版。可临时用 `cdk=` 和 `channel=alpha` 确认[其他通道](./Integration.md#请求参数)是否有包，排查后恢复原通道。

如果不带平台参数只能查到很旧的版本，可能是项目按平台发布前留下的共用包。请使用当前上传配置，仍有问题时[联系我们核查](#提问时需要提供什么)。

### `code == 0`，为什么没有 `url`？

未填写 CDK 或传入的版本与最新版本相同时，都可能没有下载地址。先用 [`version_name` 比较版本](./Integration.md#检查更新流程)。有更新但没填 CDK 时，仍可从原渠道下载。

### 为什么传了 `current_version`，仍然拿到全量包？

核对本地版本名，包括 `v` 前缀。增量包尚未生成或体积接近全量包时，服务端可能直接返回全量包。按响应的 [`update_type`](./Integration.md#下载与安装) 安装即可。

### 下载链接失效或下载失败怎么办？

链接过期后重新请求版本接口。若拿到了链接却下载失败，查看[下载错误码](./ErrorCode.md#业务逻辑错误码)，尤其是流程测试 CDK（8009）和当日次数已用完（7003）。

## 提问时需要提供什么？

开发接入请联系 **QQ 1751971337**，用户下载、CDK 等售后问题请加入 **QQ 群 995458883**。

请提供项目地址、RID、客户端版本、本地和目标资源版本、`os` / `arch` / `channel`、HTTP 状态和 `code` / `msg`。上传问题可附上 Action 日志。分享前去掉 CDK、上传 Token、完整请求 URL 和下载链接。
