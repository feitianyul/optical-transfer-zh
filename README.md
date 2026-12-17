---

## 安卓接收端（APK）

手机只做接收。装 `optical-transfer-receiver-android-0.1.0.apk`（[最新 Release](https://github.com/feitianyul/optical-transfer-zh/releases/latest)），打开摄像头对着电脑屏幕上跑的发送端即可。

- 系统要求：安卓 8.0（API 26）及以上，只申请**摄像头**一个权限，不联网、不读写存储、无第三方 SDK。
- 它是个薄 WebView 外壳，装在里面的就是 `release/optical-transfer-receiver.html` 本身——和电脑端浏览器跑的是同一份解码实现（同一份 zxing wasm、同一套喷泉码协议），不是重写的第二套代码。
- 外壳只做三件安卓上必须做的事：授予摄像头（`onPermissionRequest` + 运行时权限）、`FLAG_KEEP_SCREEN_ON` 保持常亮、隐藏安卓 WebView 里不存在的「屏幕采集」选项（没有 `getDisplayMedia`）。
- 关键点：`getUserMedia` 只在安全上下文可用，所以用 `WebViewAssetLoader` 把 assets 映射到 `https://appassets.androidplatform.net`，而不是 `file://`。
- 源码在 fork 的 `android/` 目录；APK 由 [`.github/workflows/android-apk.yml`](.github/workflows/android-apk.yml) 从该分支构建（CI 用 debug 证书签名，因此仓库里不存任何私钥），可自行复现。

发送端仍然只跑在电脑上：手机屏幕对着电脑摄像头这条反向路径能用，但手机屏幕小、刷新与对焦都不占优，实际吞吐远不如「电脑发、手机收」。
