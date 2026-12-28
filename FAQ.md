# 常见问题

## 接入与使用

### 接入费用和合作方式如何确认？

开发者免费接入。用户可以继续从 GitHub 免费下载，也可以付费订阅 Mirror 酱的加速服务。我们会把部分订阅收入分给开发者。具体合作方式可以和**项目接入 QQ 1751971337** 聊聊。

### 还没拿到 RID，怎么开始？

把 GitHub 仓库地址发给我们就好。我们会分配资源 ID（RID），在接入 PR 里列出每个包的 RID 和平台参数。直接用对应包的那一行，无需根据仓库名猜测。

### 接入后会自动加入官网项目列表吗？

会。所有接入项目都会上架官网的[应用一览](https://mirrorchyan.com/zh/projects)，无需单独申请。想修改名称、简介、Logo 或下载选项，把项目页面和要改的内容发给项目接入 QQ 即可。

## 上传与多平台发布

### 如何设置仓库的 MirrorChyanUploadToken？

在自己的 GitHub 仓库打开 `Settings` → `Secrets and variables` → `Actions` → `New repository secret`。名称填 `MirrorChyanUploadToken`，值填我们单独发给你的上传 Token。不能用用户 CDK 代替，也不要把 Token 写入代码、PR、日志或发给 AI。

### 已有 MIRRORCHYANUPLOADTOKEN，无法再创建 MirrorChyanUploadToken？

GitHub 把 Secret 名称显示为大写，工作流里的 `secrets.MirrorChyanUploadToken` 可以正常读取。无需重复创建。编辑时看不到原值，点击 `Update secret` 会覆盖原值。

### 同时发布多个 GUI，需要几个 RID？

每个 GUI 有自己的 RID。比如同时发布 MXU 版和 MFAAvalonia 版，就需要两个 RID。同一个 GUI 的不同平台可以共用 RID。如果系统、架构和通道都相同，还要让客户端分别选中 ZIP 和 EXE，就需要分开。我们会在接入 PR 里标明。

### Action 上传成功，但新架构未出现？

- **客户端查不到版本**。用下面的 404 排查步骤核对请求。若参数匹配仍然报错，附上上传记录，请我们核查该平台的资源配置。
- **官网缺少下载选项**。把项目页面和新架构的上传记录发给项目接入 QQ，我们会更新项目列表。

## 版本检查与下载

### 返回 404（code 8001）怎么排查？

服务器没找到符合请求条件的包。把客户端实际发出的参数和接入 PR、上传记录逐项对照。

1. **RID 和版本**。是否使用了目标包的 RID？是否已有成功上传且可用的版本？
2. **系统和架构**。上传时填了哪些 `os`、`arch`，请求时就传哪些。比如上传时只填了 `os=win`，请求时多传一个 `arch=x64` 就可能找不到包或拿到另一个包。
3. **发布通道**。默认 `stable` 只查正式版。可以临时用 `cdk=&channel=alpha` 查询所有通道中最新的版本，确认是否只发了测试版。排查后恢复原通道。

使用通用 GUI 时，注意两个客户端对 `mirrorchyan_multiplatform` 的处理不同。

| GUI | 实际发送的平台参数 |
| --- | --- |
| [MXU](https://github.com/MaaXYZ/MXU/blob/99714174dfc6fae4242690c1e90d78614d345dd5/src/services/updateService.ts#L296-L310) | 自动检测系统和架构，设成 `false` 也不会关闭这两个参数 |
| [MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia/blob/0e49a2497178fa7e44d3a260a6583c3b9ee0196e/MFAAvalonia/Helper/Updates/VersionChecker.Versions.cs#L547-L566) | 检查项目资源时，设成 `true` 会同时发送系统和架构，否则都不发 |

去掉平台参数后能查到旧版？项目以前可能只发一个通用包，后来才按平台分别发布。请以最新的上传记录为准。

### `code == 0`，为什么没有 `url`？

未填写 CDK 或传入的版本与最新版本相同时，都可能没有下载地址。先用 `data.version_name` 和本地版本比较。有更新但没填 CDK 时，仍可从原渠道下载。

### 为什么传了 `current_version`，仍然拿到全量包？

核对本地版本名，包括 `v` 前缀。增量包尚未生成或体积接近全量包时，服务端可能直接返回全量包。收到 `update_type=full` 就走全量安装流程，不要尝试读取增量清单。

### 下载链接失效或下载失败怎么办？

链接过期时，重新检查更新，使用新响应里的链接和校验值。如果刚拿到链接就下载失败，先看下载请求返回的 `code`。

- `8009` 表示使用了流程测试 CDK，实际下载需要正式 CDK。
- `7003` 表示今天的下载次数已用完。请明天再试，并确认下载器只用单连接，多线程或分片下载可能重复扣次。

其他返回值可以在[错误代码表](./ErrorCode.md)里按数字查找。

## 提问时需要提供什么？

开发接入请联系 **QQ 1751971337**，用户下载、CDK 等售后问题请加入 **QQ 群 810818104**。

请发来项目地址和 RID，说明你用的客户端及版本，以及想从哪个版本升级到哪个版本。接口报错时附上 `os`、`arch`、`channel`、HTTP 状态和 `code` / `msg`。上传问题可以附上 Actions 日志。分享前去掉 CDK、上传 Token、完整请求 URL 和下载链接。
