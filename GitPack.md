# Git Pack 源码热更新接入

## 我的项目需要这种方式吗？

**你的更新器会在用户电脑上执行 `git fetch`，再切换到分支的最新提交吗？** 如果会，可以考虑 Git Pack。直接解压 ZIP 只会改工作区文件，HEAD 还停在旧提交上。用 Git Pack 导入对象后，更新器能像平时一样检出目标提交。

如果用户下载的是 Release 压缩包或安装包，按[快速开始](./QuickStart.md)接入即可。

## 开始前需要准备什么？

先确认更新器在哪个本地仓库工作，再看接入 PR 里指定的**源码 RID**、分支、通道和请求示例。源码有单独的 RID，启动器和运行时仍按原来的方式更新。

每个快照包含一个提交和它的完整目录树，不带父提交历史。`/latest` 只提供最新发布的版本。如果首次启动必须检出指定 tag，请保留原来的下载方式。

## 客户端版本与请求

### 从 HEAD 计算当前版本

读取 HEAD 的 **committer 时间**，按 UTC 格式化为 `YYYYMMDDHHmmss`。在源码仓库中运行下面的 Python 示例就能得到本地版本号。

```python
import subprocess
from datetime import datetime, timezone

raw = subprocess.check_output(["git", "cat-file", "commit", "HEAD"])
headers = raw.split(b"\n\n", 1)[0].splitlines()
committer = next(line for line in headers if line.startswith(b"committer "))
timestamp = int(committer.rsplit(b" ", 2)[1])
current_version = datetime.fromtimestamp(timestamp, timezone.utc).strftime("%Y%m%d%H%M%S")
print(current_version)
```

使用 pygit2 时，直接从 commit 对象的 `commit_time` 取时间戳。不要使用 author 时间、短 SHA 或 Release 标签。父提交缺失时，`git log` 和 `git show` 可能失败，读取单个对象用 `git cat-file`。

### 请求最新版本

把下面的 `YOUR_PACK_RID` 和 `stable` 换成 PR 指定的源码 RID 和通道。`current_version` 填上一步算出的版本号，不传 `os`、`arch`。先留空订阅码（CDK）查一次版本。

```http
GET https://mirrorchyan.com/api/resources/YOUR_PACK_RID/latest?current_version=20261116083000&channel=stable&cdk=
```

- 没有仓库、没有 HEAD 或需要完整快照时，省略或留空 `current_version`。用户填了 CDK 就通过查询参数 `cdk` 传入，未填写时保留 `cdk=`。不要记录 CDK、完整请求地址或下载链接。
- 只有 HTTP 2xx 且 `code == 0` 时才读取 `data`。请求失败时保留原 Git 源。`7001` 和 `7002` 分别表示 CDK 过期和无效，`8001` 则要核对源码 RID、通道和上传记录。
- **只判断 `data.version_name` 和本地版本是否相等**。如果上游回退了分支，服务器返回的时间戳可能更早，客户端仍应允许更新到该提交。
- 需要更新但没有 `url` 时，提示填写 CDK 或使用原 Git 源。手动和自动检查应遵循同一更新源设置，切换来源时告知用户。

## 下载包里有什么？

完整快照和增量快照都返回 `update_type=pack`。确认包类型后再下载。

1. 用 `data.url` 单连接下载 ZIP，允许重定向，关闭多线程和分片。检查 HTTP 状态，遇到 JSON 错误响应就停止。链接过期时重新检查更新，后续步骤使用新响应的字段。
2. 计算 ZIP 的 SHA-256，与同一响应里的 `data.sha256` 比对。校验值缺失或不匹配时停止，不要导入对象。
3. 解压到临时目录。写入每个条目前检查路径和链接，拒绝绝对路径、`..` 路径段、Windows 盘符和 UNC 路径。确保解析和实际写入的位置都在临时目录内。

解压后可以看到一对 `.pack`、`.idx` 文件和 `meta.json`。下面是完整快照的例子。

```json
{
  "commit": "<目标提交的完整对象 ID>",
  "base": ""
}
```

`commit` 指定目标提交。`base` 为空表示完整快照，非空表示增量快照，值为基准提交的完整对象 ID。增量包省略了基准版本已有的对象，可以跨版本更新。两种包都不能直接覆盖工作区。

## 如何更新本地仓库？

1. **保护本地状态**。保存更新前的 HEAD 和跟踪引用，妥善处理用户未提交的修改。首次导入完整快照时，如果本地没有仓库，先执行 `git init`。
2. **校验基准**。要求 `commit` 为完整对象 ID，`base` 为完整对象 ID 或空字符串。`base` 非空时必须等于本地 HEAD。若不匹配，丢弃增量包，留空 `current_version` 重新请求完整快照。
3. **导入对象**。将 `.pack` 的二进制内容送入 `git index-pack --fsck-objects --stdin`，Git 会生成索引。快照可能缺父提交，不要添加要求历史连通的 `--strict`。
4. **验证目标**。用 `git rev-list --objects --no-walk <commit>` 检查目标提交的树和文件是否齐全。按上文算法计算该提交的 UTC 版本名，必须与响应一致。失败时不改引用和工作区，可改用完整快照重试。
5. **标记缺失的历史**。用 `git cat-file commit <commit>` 查看 `parent` 行。如果本地缺少任何一个父提交，用 `git rev-parse --git-path shallow` 找到浅克隆边界文件。保留原有记录，加入目标提交的完整 ID，再原子写回。这样 Git 遍历历史时就会在这里停下。
6. **检出源码**。确认运行时兼容、本地 HEAD 和工作区未在更新期间变化，再更新跟踪引用，例如 `git update-ref refs/remotes/origin/main <commit>`（分支按项目替换）。沿用现有检出流程，避免用 `reset --hard` 丢弃本地修改。
7. **同步依赖并验证**。确认 HEAD、工作区和依赖都正确后才报告成功。如果更新中断，下次启动时先完成检出和依赖同步，或恢复之前的引用、工作区和依赖，再检查新版本。

### 使用 pygit2 的客户端

可以用临时 bare 仓库导入配对的 `.pack` 和 `.idx`，通过 `objects/info/alternates` 读取正式仓库已有的对象。为目标提交创建临时引用，复制现有 shallow 边界，按上面的规则补齐缺失父提交对应的边界。

通过目标校验后，把对象和 shallow 边界同步到正式仓库，再走原有检出流程。清理临时目录前，确认正式仓库能独立读取目标对象。

## 上线前验证

- [ ] 真实旧版本能更新到目标提交。完整和增量快照均可用，含新增、修改、删除文件和跨版本更新。
- [ ] 基准不符时改取完整快照，分支回退时能检出指定提交。成功后再次检查不重复更新。
- [ ] 缺少父提交时可正常检出和启动。需要连续更新记录时另行保存，浅历史可能缺少中间提交。
- [ ] 遇到运行时不兼容、本地修改、下载损坏或检出中断，仍能保留或恢复可用版本。
- [ ] 如果依赖子模块、Git LFS 文件或仓库外的资源，确认客户端能单独获取这些内容。
- [ ] CDK 无效或断网时能提示原因，用户能看出实际更新源，也能切回原 Git 源。
