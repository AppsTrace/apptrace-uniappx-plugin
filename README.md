# Apptrace uni-app x Demo

Apptrace 是一个移动应用推广追踪平台，支持免填写邀请码、安装渠道归因和推广效果统计，也可通过推广链接唤醒 App 并传递业务参数。[访问 Apptrace 官网](https://www.apptrace.cn/)

本仓库是 Apptrace 的 uni-app x 官方示例，用于测试 Android 和 iOS 的**安装参数回调**和**链接唤醒回调**。

## 开始前

- 本示例已在 **HBuilderX 5.34、uni-app x VDOM 模式**验证，使用 `unix-apptrace 1.2.1`。Android 需要 API 23 或以上及 `arm64-v8a`，插件的 iOS 最低部署版本为 12。
- 准备 [Apptrace Console](https://www.apptrace.cn/) 里的测试应用、对应平台的 AppKey 和测试链接。要完整验证安装归因或唤醒，请准备一台真机。

## 1. 导入插件

1. 在 HBuilderX 中打开本仓库的 `unix-example` 目录。
2. 从 [DCloud](https://ext.dcloud.net.cn/plugin?name=unix-apptrace#detail) 插件市场把 **`unix-apptrace` 1.2.1** 导入 `unix-example`，确认生成 `unix-example/uni_modules/unix-apptrace/package.json`。

## 2. 填写本地配置

下面的路径相对于 `unix-example/uni_modules/unix-apptrace/`。

| 平台 | 文件 | 填写内容 |
| --- | --- | --- |
| Android | `utssdk/app-android/AndroidManifest.xml` | 把 `YOUR_APPTRACE_APP_KEY` 和 `YOUR_APPTRACE_SCHEME` 分别换成控制台分配的 Android AppKey 和 Scheme。 |
| iOS | `utssdk/app-ios/Info.plist` | 把 `YOUR_APPTRACE_APP_KEY` 换成控制台分配的 iOS AppKey。 |
| iOS 唤醒 | `utssdk/app-ios/UTS.entitlements` | 在 `com.apple.developer.associated-domains` 中加入控制台分配的 `applinks:` 条目，并为测试应用启用 Associated Domains。 |

## 3. 运行并验证

在 HBuilderX 中制作该项目的 **自定义调试基座**，然后在「运行到手机或模拟器」中选择对应平台和自定义基座。修改 AppKey、Scheme 或关联域后，需要重新制作基座。基座制作方法参见 [DCloud Custom Base](https://uniapp.dcloud.net.cn/tutorial/run/run-app.html) 文档。

| 要验证的功能 | 怎么测 | 预期结果 |
| --- | --- | --- |
| 安装参数 | 用未安装过该测试包的设备打开带测试参数的 Apptrace 链接。完成安装后首次打开 Demo，点击「获取安装参数」。 | 首页「安装参数」显示回调内容，可核对其中的 `paramsData`。 |
| 链接唤醒 | 在已安装并配置好唤醒的设备上打开带测试参数的 Apptrace 链接。 | App 被拉起后自动弹出「唤醒参数」，可核对弹窗内容。 |

## 常见问题

- **找不到 `unix-apptrace`**：检查插件是否导入到了当前打开的 `unix-example/uni_modules/unix-apptrace`。
- **返回 `40007` 或 iOS 提示 `The app key is not available`**：核对 AppKey 与控制台测试应用是否对应，再确认设备运行的是更新配置后生成的自定义基座。

完整接入说明见 [Apptrace Docs](https://www.apptrace.cn/docs/integration/unix)。
