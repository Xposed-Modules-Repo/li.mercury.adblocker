# ADBlocker

[User guide](https://github.com/lihenggui/ADBlocker#readme) · [Source code](https://github.com/lihenggui/ADBlocker) · [Report an issue](https://github.com/lihenggui/ADBlocker/issues) · [简体中文](#简体中文)

ADBlocker blocks ads and trackers in Android apps with filter lists from EasyList, uBlock Origin and AdGuard. Choose which apps to filter, see which requests were blocked and create rules from a recording. Filtering runs on your device. ADBlocker sends no telemetry.

<p>
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="31%" alt="Overview of filtering and blocked requests">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="31%" alt="Choosing apps to filter">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="31%" alt="Filter list subscriptions">
</p>

## Get started

1. Install the [APK](https://github.com/Xposed-Modules-Repo/li.mercury.adblocker/releases/latest). It includes the app, root module and optional LSPosed module.
2. Open ADBlocker and choose your apps and filter lists. In root mode, grant root access. This leaves Android’s VPN slot free. Without root, allow ADBlocker to create a local VPN.
3. Check **Overview** for blocked requests. To see why a request was blocked, start a recording in **Activity** and reopen the app you want to check.

Both modes support arm64 and x86_64. Root mode requires Android 12 or later and a GKI kernel version 5.10 or newer. VPN mode requires Android 10 or later.

## When to use LSPosed

Most apps need no LSPosed module. Some apps reject ADBlocker’s local certificate, so ADBlocker can filter those connections only by domain. Open **Apps**, select the affected app and look for **Domains that reject the certificate**.

In root mode, the optional module can restore HTTPS URL filtering for some of these apps. It requires LSPosed or Vector with Xposed API 101 or later. Keep the app selected in ADBlocker, limit the module’s scope to the affected app and restart that app. No system framework scope is needed.

For these connections, ADBlocker verifies the server against Android’s system certificates in place of the app’s certificate pins. Read the [limits of HTTPS inspection](https://github.com/lihenggui/ADBlocker/blob/main/SECURITY.md#limits-of-https-inspection) before enabling it.

To update, install the new APK over the existing app and open ADBlocker once.

[GPL-3.0-only](https://github.com/lihenggui/ADBlocker/blob/main/LICENSE)

---

## 简体中文

[使用指南](https://github.com/lihenggui/ADBlocker/blob/main/README.zh-CN.md) · [源代码](https://github.com/lihenggui/ADBlocker) · [反馈问题](https://github.com/lihenggui/ADBlocker/issues)

ADBlocker 使用 EasyList、uBlock Origin 和 AdGuard 等过滤列表，拦截 Android 应用内的广告和跟踪请求。你可以选择要过滤的应用，查看被拦截的请求，也可以从录制的请求创建规则。过滤在设备上完成，ADBlocker 不发送遥测数据。

<p>
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/zh-CN/images/phoneScreenshots/1.png" width="31%" alt="概览中的过滤状态和拦截统计">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/zh-CN/images/phoneScreenshots/2.png" width="31%" alt="选择要过滤的应用">
  <img src="https://raw.githubusercontent.com/lihenggui/ADBlocker/v0.1.20/fastlane/metadata/android/zh-CN/images/phoneScreenshots/3.png" width="31%" alt="订阅的过滤列表">
</p>

### 开始使用

1. 下载并安装 [APK](https://github.com/Xposed-Modules-Repo/li.mercury.adblocker/releases/latest)。应用、root 模块和可选的 LSPosed 模块都在同一个安装包里。
2. 打开 ADBlocker，选择要过滤的应用和过滤列表。有 root 权限时，按提示授权即可，系统 VPN 通道仍可供其他应用使用。没有 root 权限时，允许 ADBlocker 建立本地 VPN。
3. 在「概览」查看拦截统计。想了解某个请求为什么被拦截，可以在「活动」中开始录制，然后重新打开对应的应用。

两种模式均支持 arm64 和 x86_64。root 模式需要 Android 12 及以上版本和 GKI 5.10 或更新的内核。VPN 模式需要 Android 10 及以上版本。

### 什么时候需要 LSPosed

大多数应用无需启用 LSPosed 模块。部分应用会拒绝 ADBlocker 的本地证书，此时相关连接只能按域名过滤。在「应用」中点开对应的应用，即可查看「不接受证书的域名」。

在 root 模式下，部分应用可以通过这个模块恢复 HTTPS 按网址过滤。需要支持 Xposed API 101 或更高版本的 LSPosed 或 Vector。请在 ADBlocker 中保持该应用的过滤开关开启，在模块作用域中只勾选受影响的应用，然后重启该应用。无需勾选系统框架。

对于这些连接，ADBlocker 会使用 Android 系统信任的证书验证服务器，取代应用原有的证书固定检查。启用前请阅读 [HTTPS 检查的限制](https://github.com/lihenggui/ADBlocker/blob/main/SECURITY.md#limits-of-https-inspection)。

更新时，直接覆盖安装新版 APK，再打开一次 ADBlocker 即可。

[GPL-3.0-only 许可证](https://github.com/lihenggui/ADBlocker/blob/main/LICENSE)
