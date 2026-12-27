# iOS 订阅源

[返回首页](./README.md) · [快速开始](./QuickStart.md)

Mirror 酱为每个 iOS 应用提供独立的订阅源。AltStore、SideStore 和 Feather 都支持添加多个订阅源，你无需在应用里另写更新器。

## 如何提供订阅链接？

把下面的链接放到 README 或 Release 里。将 `<rid>` 换成接入 PR 中 IPA 对应的资源 ID，保留 `<cdk>` 让用户填写自己的订阅码。**请勿公开含有 CDK 的链接。**

| 订阅范围 | 订阅链接 |
| --- | --- |
| 仅稳定版 | `https://mirrorchyan.com/api/resources/<rid>/altsource/<cdk>` |
| 稳定版和 Beta | `https://mirrorchyan.com/api/resources/<rid>/altsource/<cdk>?channel=beta` |
| 稳定版、Beta 和 Alpha | `https://mirrorchyan.com/api/resources/<rid>/altsource/<cdk>?channel=alpha` |

`channel` 默认是 `stable`。订阅源只列出所选范围内的最新版本，无需传 `os`、`arch` 或 `current_version`。

## 发版时要改哪个版本号？

在 IPA 的 `Info.plist` 里递增 `CFBundleShortVersionString`，例如从 `1.2.0` 改到 `1.2.1`。如果它与同一通道的最新版本相同，即使改了 GitHub tag 或构建号（`CFBundleVersion`），Mirror 酱也会拒绝上传。
