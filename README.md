# ADBlocker

[User guide](https://github.com/lihenggui/ADBlocker#readme) · [Source code](https://github.com/lihenggui/ADBlocker) · [Report an issue](https://github.com/lihenggui/ADBlocker/issues) · [简体中文](#简体中文)

ADBlocker uses EasyList, uBlock Origin and AdGuard filter lists to block ads and trackers in Android apps. Select an app and record its requests in **Activity** to see why a request was blocked or create a rule for that app. Filtering runs on your device. ADBlocker sends no telemetry.

<p>
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="31%" alt="Overview of filtering and blocked requests">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="31%" alt="Choosing apps to filter">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="31%" alt="Filter list subscriptions">
</p>

## Installation

Install the [APK](https://github.com/Xposed-Modules-Repo/li.mercury.adblocker/releases/latest), open ADBlocker and select your apps and filter lists. The APK includes the root module and the optional LSPosed module.

- On rooted devices, grant ADBlocker root access when prompted. Root mode leaves the VPN slot free and requires Android 12 or later with a GKI kernel version 5.10 or newer.
- Without root, allow ADBlocker to create a local VPN. VPN mode requires Android 10 or later.

Both modes support arm64 and x86_64. To update, install the new APK over the existing app and open ADBlocker once.

## When to use LSPosed

If an app rejects ADBlocker's local certificate, ADBlocker filters those connections by domain only. To check, open **Apps**, select the app and look for **Domains that reject the certificate**.

In root mode, the optional module can restore HTTPS URL filtering for some of these apps. It requires LSPosed or Vector with Xposed API 101 or later. Keep filtering enabled for the app in ADBlocker. Limit the module's scope to the affected app, leave **System Framework** unchecked and restart the app.

For these connections, ADBlocker verifies the server against Android's system certificates in place of the app's certificate pins. Review the [limits of HTTPS inspection](https://github.com/lihenggui/ADBlocker/blob/main/SECURITY.md#limits-of-https-inspection) before enabling the module.

[GPL-3.0-only](https://github.com/lihenggui/ADBlocker/blob/main/LICENSE)

---

## 简体中文

[使用指南](https://github.com/lihenggui/ADBlocker/blob/main/README.zh-CN.md) · [源代码](https://github.com/lihenggui/ADBlocker) · [反馈问题](https://github.com/lihenggui/ADBlocker/issues)

ADBlocker 使用 EasyList、uBlock Origin 和 AdGuard 等过滤列表，拦截 Android 应用内的广告和跟踪请求。选好要过滤的应用后，可以在「活动」中录制请求、查看拦截原因，并为该应用创建规则。过滤在设备上完成，ADBlocker 不发送遥测数据。

<p>
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/zh-CN/images/phoneScreenshots/1.png" width="31%" alt="概览中的过滤状态和拦截统计">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/zh-CN/images/phoneScreenshots/2.png" width="31%" alt="选择要过滤的应用">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/zh-CN/images/phoneScreenshots/3.png" width="31%" alt="订阅的过滤列表">
</p>

### 安装

安装 [APK](https://github.com/Xposed-Modules-Repo/li.mercury.adblocker/releases/latest)，打开 ADBlocker，选择要过滤的应用和过滤列表。安装包已包含 root 模块和可选的 LSPosed 模块。

- 设备已 root 时，按提示授予 ADBlocker root 权限。此模式不占用系统 VPN 通道，需要 Android 12 及以上版本和 GKI 5.10 或更新的内核。
- 设备未 root 时，允许 ADBlocker 建立本地 VPN。此模式需要 Android 10 及以上版本。

两种模式均支持 arm64 和 x86_64。更新时，覆盖安装新版 APK，再打开一次 ADBlocker 即可。

### 什么时候需要 LSPosed

如果应用拒绝 ADBlocker 的本地证书，相关连接只能按域名过滤。打开「应用」，点选对应的应用，查看「不接受证书的域名」。

在 root 模式下，部分应用可通过此模块恢复 HTTPS 按网址过滤。请使用支持 Xposed API 101 或更高版本的 LSPosed 或 Vector。保持 ADBlocker 对该应用的过滤，在模块作用域中只勾选受影响的应用，然后重启该应用。无需勾选「系统框架」。

对于这些连接，ADBlocker 会使用 Android 系统信任的证书验证服务器，取代应用原有的证书固定检查。启用模块前请阅读 [HTTPS 检查的限制](https://github.com/lihenggui/ADBlocker/blob/main/SECURITY.md#limits-of-https-inspection)。

[GPL-3.0-only 许可证](https://github.com/lihenggui/ADBlocker/blob/main/LICENSE)
