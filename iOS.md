# iOS 订阅源

[返回首页](./README.md) · [快速开始](./QuickStart.md)

**每个应用都有独立的订阅链接。** AltStore、SideStore 和 Feather 都支持多个订阅源，可以按应用分别添加。

## 如何添加订阅源？

选好通道，把 `<rid>` 换成应用的资源 ID（RID），`<cdk>` 换成自己的 Mirror 酱订阅码，再用这个链接添加订阅源。

| 通道 | 订阅链接 |
| --- | --- |
| 稳定版 | `https://mirrorchyan.com/api/resources/<rid>/altsource/<cdk>` |
| Beta 测试版 | `https://mirrorchyan.com/api/resources/<rid>/altsource/<cdk>?channel=beta` |
| Alpha 测试版 | `https://mirrorchyan.com/api/resources/<rid>/altsource/<cdk>?channel=alpha` |

**请勿分享含有 CDK 的订阅链接。**

## 开发者如何接入？

按[快速开始](./QuickStart.md)接入，在上传工作流的 `matrix.include` 中核对 IPA 配置：

```yaml
- os: ios
  arch: arm64
  filename: '*.ipa'
```

照常在 GitHub Release 发布 IPA 即可。分享订阅链接时，填好应用的 RID，保留 `<cdk>` 让用户自己填写。
