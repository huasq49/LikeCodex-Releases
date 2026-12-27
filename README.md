# LikeCodex

Android 手机上的 AI 工作区。闭源发行，仅提供安装包、版本说明和第三方许可。

[下载 2.2.4 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v2.2.4/LikeCodex.apk) · [官网与镜像测速](https://likecodex.tolike.cn/download) · [入门指南](https://likecodex.tolike.cn/docs)

Android 8.0 及以上，ARM64 / x86_64。一个正式签名安装包。

## 本版更新

# LikeCodex 2.2.4

- 在「设置 → 构建与产物 → Android 工程」选择 APK 或 AAB，保存构建包。在终端运行 python3 LikeCodex-build.pyz，核对命令后确认构建。
- 修复下载校验成功后按钮仍显示「请稍候」的问题。旧版遇到此情况，可关闭后重新打开更新面板。

## 使用范围

- 原生构建需要外部 Python 3.9+、JDK、Android SDK 和 Gradle，已在电脑终端验证。手机可直接生成 ZIP 和离线网页 APK。
- likeAIPro 已验证接口地址及未授权响应，缺少测试密钥，未验证带密钥对话。

## SHA-256

`65b2ebe5c02ce35288015fb31946070084cfb01ead891fc821cef56251da305c`

第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。部分声明适用于旧版 LikeCodex。
