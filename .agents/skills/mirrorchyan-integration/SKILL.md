---
name: mirrorchyan-integration
description: 为应用接入或排查 Mirror 酱（MirrorChyan）更新。用于根据官方接入 PR 配置通用 GUI，或在自研客户端实现版本检查、CDK 下载、增量安装及指定的 Git Pack 源码更新。
---

# Mirror 酱客户端接入

## 先读接入 PR

先从接入 PR 或用户提供的官方说明中确认要下载哪个包，核对资源 ID（RID）、系统、架构、通道和请求示例。只追问当前任务缺少的信息。

- 尚无官方 RID 时，先解释方案，请用户把仓库地址和要分发的包名发给项目接入 QQ 1751971337。拿到 RID 后再修改配置和请求接口。不要按仓库名猜 RID，也不要提交占位值。
- 官方负责提供和验证上传工作流。不要自行编写上传或触发步骤。收到 PR 后按[快速开始](https://github.com/MirrorChyan/docs/blob/main/1.%20快速开始.md#收到接入-pr-后)指导维护者设置仓库 Secret。不要索取上传 Token 或真实 CDK。
- 不同 GUI 各用独立 RID。同一产品的 ZIP 与安装包能按系统或架构区分时可共用 RID，系统、架构和通道都相同时须分开。遇到 404 先[核对上传和请求参数](https://github.com/MirrorChyan/docs/blob/main/5.%20常见问题.md#返回-404code-8001怎么排查)，不要据此改 RID 或把正式用户切到测试通道。

## 按实际更新方式修改

接入后项目都会上架官网。若只需添加下载入口，使用项目下载页链接，保留原有渠道，无需改客户端。修改官网简介、Logo 等信息请联系项目接入 QQ。

在 README、Release 或项目官网分享项目下载页时，保留 `rid` 等原有参数，按入口设置固定的 [`source`](https://github.com/MirrorChyan/docs/blob/main/2.%20自研客户端集成指南.md#来源统计)。已有 `source` 时沿用。

### 已支持的通用 GUI

先核对 MXU、MFAAvalonia 等 GUI 的实际版本和 PR 已有改动。复用内置更新能力，配置完整时直接验证，无需新写更新器。

使用 [ProjectInterface V2](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/3.3-ProjectInterfaceV2协议.md) 时，核对 `interface.json` 的 `mirrorchyan_rid`、`github` 和 GUI 实际读取的版本号，按 [Schema](https://github.com/MaaXYZ/MaaFramework/blob/main/tools/interface.schema.json) 校验。

检查 GUI 实际发送的 `os`、`arch` 和上传时是否一致。MXU 自动检测系统和架构，`mirrorchyan_multiplatform` 设为 `false` 也会发送这两个参数。MFAAvalonia 检查项目资源时，设为 `true` 会同时传系统和架构，否则都不传。如果 GUI 无法按上传时的参数请求更新，告知维护者具体差异，联系项目接入人员核对发布包。

### 自研客户端

阅读[客户端集成](https://github.com/MirrorChyan/docs/blob/main/2.%20自研客户端集成指南.md)，复用现有更新界面、HTTP 库、凭据存储和安装流程。只需下载入口时，不引入自动安装。

1. 提供可留空、掩码显示的 CDK 输入框和官网入口。日志、遥测、导出和崩溃报告中去掉 CDK、完整请求和下载链接。
2. 每次检查只异步请求一次 `/latest`。直接带上用户填写的 CDK，未填才传 `cdk=`。不要先用空 CDK 查版本再带 CDK 取链接。平台参数按目标包填写，只支持全量安装时留空 `current_version`。检查 HTTP 状态和业务码，失败按[错误代码表](https://github.com/MirrorChyan/docs/blob/main/6.%20错误代码表.md)提示，保留其他更新渠道。
3. 按项目的版本规则比较 `data.version_name`。有更新时使用同一响应的 `url`，无链接则走原下载源。单连接下载，安装前校验本次响应的 SHA-256。
4. 按 `update_type` 安装。[增量包](https://github.com/MirrorChyan/docs/blob/main/2.%20自研客户端集成指南.md#增量更新)按需生成，收到 `full` 就全量安装，不要轮询等待增量包。APK、EXE 走完整安装流程。失败时保留可恢复版本，成功后才记录新版本。

### Git Pack 源码更新

仅在明确要求用 Git Pack 更新本地源码仓库时，按 [Git Pack 指南](https://github.com/MirrorChyan/docs/blob/main/4.%20Git%20Pack%20源码热更新接入.md)实现。使用独立源码 RID，按 HEAD 的 committer 时间（UTC）生成版本名，只比较是否相等。全量和增量都要导入 Git 对象并检出，不能按普通 ZIP 覆盖。启动器和运行时仍走原发布流程。

## 验证结果

按对应指南测试。临时调低版本号只能测更新提示，增量安装要用真实旧版。没有正式 CDK 时，可留空 CDK 检查版本，用模拟响应测试异常处理。流程测试 CDK 即使拿到链接，下载时也会返回 8009。分别说明哪些步骤已实测、哪些用模拟数据、哪些还没测。
