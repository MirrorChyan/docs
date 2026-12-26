# 自研客户端集成指南

[首次请求示例](./QuickStart.md#自研客户端) · [完整 API 文档](https://apifox.com/apidoc/shared-ffdc8453-597d-4ba6-bd3c-5e375c10c789/253583257e0) · [错误代码表](./ErrorCode.md)

已有「检查更新」功能？可以保留原来的界面，在「从 GitHub 下载」旁边加一个「Mirror 酱下载」按钮。先用[代码示例](#代码示例)查版本，再决定要不要让应用自动安装。

## 设置项

- 在设置里加一个订阅码（CDK）输入框，允许留空，输入时隐藏明文。旁边可以放一个[获取 CDK](https://mirrorchyan.com) 的链接。
- 用应用现有的凭据管理功能保存 CDK。请求链接里有 CDK，别把完整请求、CDK 或下载链接写进日志、遥测、导出的配置和崩溃报告。上传 Token 只放在 CI 里。

## API 接口

```http
GET https://mirrorchyan.com/api/resources/{res_id}/latest?current_version=&cdk=
```

启动应用或用户点「检查更新」时，异步请求一次 `/latest`，设置超时，避免频繁轮询。版本号和下载链接可以从同一次响应中取得。

### 请求参数

把路径中的 `{res_id}` 换成接入 PR 指定的资源 ID（RID）。其余参数用 HTTP 库的查询参数功能编码。

| 参数 | 如何填写 |
| --- | --- |
| `cdk` | 始终传入。用户填写了就传其值，否则传 `cdk=` |
| `current_version` | 支持增量安装时传本地版本，如 `v1.0.0`，格式与上传时一致。只支持全量或下载 APK、EXE 时留空 |
| `os` | 按 PR 填写，如 `windows`（`win`）、`linux`、`darwin`（`macos`）、`android`、`ios` |
| `arch` | 按 PR 填写，如 `386`、`amd64`（`x64`、`x86_64`）、`arm`、`arm64`（`aarch64`） |
| `channel` | 默认 `stable`，只查正式版。`beta` 在正式版和测试版中选较新版本，`alpha` 在三个通道中选最新版本 |
| `user_agent` | 可选的[客户端来源标识](#来源统计) |

**上传时没填 `arch`，请求时也要留空或省略。** 比如同一个 RID 下，Windows 安装包用 `os=win&arch=x64`，更新用的 ZIP 只填了 `os=win`。即使用户的电脑是 x64，请求 ZIP 时也只传 `os=win`，否则会拿到安装包。

### 成功响应

HTTP 2xx 且 `code == 0` 时读取 `data`。有些响应里没有下载链接、文件大小等信息。

| 字段 | 用途 |
| --- | --- |
| `version_name` | 与本地版本比较，决定是否提示更新 |
| `release_note` | 发现新版本后展示的更新日志 |
| `url` | 有时效的下载地址，取得后尽快使用，不持久缓存 |
| `sha256` / `filesize` | 本次下载包的 SHA-256 和字节数，分别用于校验和显示进度 |
| `update_type` | 根据 `full`、`incremental` 或 `pack` 选择安装方式 |
| `channel` / `os` / `arch` | 本次查询的通道、系统与架构 |
| `custom_data` / `cdk_expired_time` | 项目自定义数据、CDK 到期时间戳 |

### 失败响应

HTTP 非 2xx 或 `code != 0` 时按[错误代码表](./ErrorCode.md)处理。失败响应即使含有版本字段，也要先处理错误。

## 检查更新流程

**请求成功后先比较版本，再看有没有 `url`。** 没填 CDK 的用户也能发现新版本。以下规则适用于 Release 包。

| 检查结果 | 客户端行为 |
| --- | --- |
| 请求失败 | 提示原因，保留原有更新入口，不阻塞启动 |
| 目标版本等于或低于本地版本 | 结束检查，避免重复安装或降级 |
| 有新版本，缺少 `url` | 展示更新日志和原有下载入口，允许填写 CDK |
| 有新版本，返回 `url` | 使用本次返回的链接下载 |

按项目的版本规则比较。使用 [SemVer](https://semver.org/lang/zh-CN/) 时要注意数字和预发布标记。例如 `v1.10.0` 比 `v1.9.0` 新，直接比较字符串会得到相反的结果。按分支同步源码时，请用 [Git Pack 的比较规则](./GitPack.md#客户端版本与请求)。

### 代码示例

下面用 Node.js 18+ 查一次 Windows x64 正式版。运行 `npm install semver`，把代码保存为 `check.mjs`。按接入 PR 替换 `YOUR_RID` 和平台参数，然后运行 `node check.mjs`。

```js
import semver from 'semver';

async function checkUpdate({ rid, version, cdk = '', os = '', arch = '', channel = 'stable' }) {
  const url = new URL(`https://mirrorchyan.com/api/resources/${encodeURIComponent(rid)}/latest`);
  url.search = new URLSearchParams({ current_version: '', cdk, os, arch, channel });

  const response = await fetch(url, { signal: AbortSignal.timeout(10000) });
  const { code, data } = await response.json();
  if (!response.ok || code !== 0) {
    console.log('检查失败，仍可从 GitHub 下载', response.status, code);
    return;
  }

  if (!semver.gt(data.version_name, version)) {
    console.log('没有新版本');
    return;
  }
  console.log('发现新版本', data.version_name);
  console.log(data.url ? '可从 Mirror 酱下载' : '可从 GitHub 下载');
}

checkUpdate({ rid: 'YOUR_RID', version: 'v1.0.0', os: 'win', arch: 'x64' })
  .catch(() => console.log('检查更新失败，请稍后重试或前往 GitHub 下载'));
```

在应用里，把用户填写的订阅码传给 `cdk`。用户选择 Mirror 酱下载时，直接用 `data.url`。示例默认请求完整包，支持增量安装后再把 `current_version: ''` 改为 `current_version: version`。

## 下载与安装

1. **单连接下载**。支持 HTTP 重定向，关闭多线程和分片。仅检查版本不扣下载次数。每个 CDK 每天的下载次数有限，多个线程分别请求返回的 `url` 可能重复扣次。
2. **处理下载失败**。如果服务器返回 JSON，按[错误码](./ErrorCode.md)提示原因。链接过期就重新检查更新，下载、校验和安装都用新响应里的 `url`、`sha256` 和 `update_type`。
3. **校验文件**。安装前计算下载包的 SHA-256，与同一响应的 `sha256` 比对。缺少校验值或校验失败时停止安装，丢弃损坏的包。其他下载源使用各自的校验信息。
4. **安装更新**。同一目录一次只安装一个更新。开始前再确认本地版本没有变，文件被占用时等主程序退出再替换。全部成功后才记录新版本。

| `update_type` | 处理方式 |
| --- | --- |
| `full` | APK、EXE 交给系统安装。完整归档包先[安全解压](./Incremental.md#路径与数据保护)，再按应用的全量安装流程替换 |
| `incremental` | 按[增量更新指南](./Incremental.md)先处理删除项，再写入新文件 |
| `pack` | 仅用于 [Git Pack 源码更新](./GitPack.md)，导入 Git 对象并检出目标提交 |

传了 `current_version` 仍可能收到全量包。如果客户端不支持返回的包格式，停止安装并[检查是否选错了包](./FAQ.md#同时发布多个-gui需要几个-rid)。

## 上线前验收

- [ ] 在旧版中留空 CDK，能发现新版本并从原渠道下载。
- [ ] 使用有效 CDK，能下载、校验和安装。重启后不重复更新，本地版本更高时不降级。
- [ ] CDK 错误或过期、当前平台无包时，提示对应原因并保留备用入口。
- [ ] 超时、断网或非 JSON 响应不会阻塞启动。日志、遥测、导出和崩溃报告不含密钥或下载链接。
- [ ] 链接失效可重新获取，损坏的包不会安装。支持增量时，另做[增量安装验证](./Incremental.md#验证更新结果)。

## 来源统计

[开发者后台](https://mirrorchyan.com/zh/dashboard)会显示检查更新的次数、下载次数和按 IP 去重估算的日活。想知道用户从哪来，可以加上以下参数。

| 指标 | 参数位置 | 示例 |
| --- | --- | --- |
| 签到源 | `/latest` 的查询参数，标识用户在哪个客户端使用 CDK | `user_agent=myapp_desktop` |
| 付费源 | 官网链接的查询参数，标识用户从哪个入口访问并付费 | `https://mirrorchyan.com?source=myapp_settings` |

同一入口保持命名一致。HTTP 的 `User-Agent` 请求头不参与签到源统计。`mirrorchyan_web` 留给官网下载页使用。
