# 常见问题

## 上传与多平台发布

### 已有 MIRRORCHYANUPLOADTOKEN，无法再创建 MirrorChyanUploadToken？

不用重复创建。GitHub 会把 Secret 名称显示成大写，工作流里的 `secrets.MirrorChyanUploadToken` 可以正常读取。只有更换密钥时才需要点 `Update secret`。

### Action 上传成功，但新架构未出现？

用新架构的参数查一次版本。能查到新版，但官网下载页没列出这个架构？把项目页面和上传记录发给我们就好。如果接口返回 404，按下面的步骤排查。

## 版本检查与下载

### 返回 404（code 8001）怎么排查？

对照接入 PR 和最新的上传记录，检查客户端实际发出的请求。

1. **资源 ID（RID）**。确认目标包已上传，客户端用的是这个包的 RID。比如同时发布 MXU 版和 MFAAvalonia 版时，两个 GUI 各有自己的 RID。
2. **系统和架构**。`os` 和 `arch` 要和上传时一致。比如上传时只填了 `os=win`，请求时多传一个 `arch=x64` 就可能查不到包，或拿到另一个包。
3. **发布通道**。默认的 `stable` 只查正式版。可以临时用 `cdk=&channel=alpha` 查询所有通道中的最新版本，排查后恢复原通道。

使用通用 GUI 时，注意两个客户端对 `mirrorchyan_multiplatform` 的处理不同。

| GUI | 实际发送的平台参数 |
| --- | --- |
| [MXU](https://github.com/MaaXYZ/MXU/blob/99714174dfc6fae4242690c1e90d78614d345dd5/src/services/updateService.ts#L296-L310) | 自动检测系统和架构，设成 `false` 也不会关闭这两个参数 |
| [MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia/blob/0e49a2497178fa7e44d3a260a6583c3b9ee0196e/MFAAvalonia/Helper/Updates/VersionChecker.Versions.cs#L547-L566) | 检查项目资源时，设成 `true` 会同时发送系统和架构，否则都不发 |

去掉平台参数后只能查到旧版？项目可能从通用包改成了分平台发布，请以最新的上传记录为准。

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

把项目地址或 RID 发给**项目接入 QQ 1751971337**，说说卡在哪一步。有报错的话，附上错误码或相关的 Actions 日志就好。

发送前请隐去 CDK、上传 Token、完整请求地址和下载链接。
