# LikeCodex

Android 手机上的 AI 工作区。闭源发行，仅提供安装包、版本说明和第三方许可。

[下载 2.2.5 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v2.2.5/LikeCodex.apk) · [官网与镜像测速](https://likecodex.tolike.cn/download) · [入门指南](https://likecodex.tolike.cn/docs)

Android 8.0 及以上，ARM64 / x86_64。一个正式签名安装包。

## 本版更新

# LikeCodex 2.2.5

- 可以直接在手机上把原生 Java Android 工程编译成 APK 和 AAB。编译器随安装包提供，构建过程离线完成，源码留在手机上。
- 在「设置 → 构建与产物 → Android 工程」选择类型和版本，或在内置终端运行 `build apk`、`build aab release`。确认后可查看进度，在产物卡片中保存或分享。APK 可以直接安装，AAB 供分发使用。
- 修复工具执行后模型长时间未返回内容时，内置核心过早断开的问题。模型服务返回超时时会给出中文提示，不自动重复执行工具。
- 只有失败消息等待重试时，也能从终端或构建页打包。失败消息保留，正常排队中的任务仍按顺序处理。

## 适用范围

- 支持标准单应用模块 Java、Android 资源、assets、兼容 dx 的本地 JAR 及固定的 API 21–35 配置。暂不支持 Kotlin、Compose、NDK、AAR、在线依赖解析及自定义 Gradle 流程。
- 同一应用 ID 的 debug 和 release 分别使用本机密钥。卸载 LikeCodex 会丢失这些密钥，请勿用它们替代已有应用的商店上传密钥。
- 已在 x86_64 Android 虚拟机上从源码编译、验证签名并运行 APK 和由 AAB 转换的安装包。ARM64 真机未测。超时回归使用可控的慢响应和 HTTP 504，未实测付费 DeepSeek 和 likeAIPro 对话。

## SHA-256

`eedbb555ad2cea09fb54c1dfb2b55a6f861a19b45f43d1409b9a6f1f7cbd28bb`

第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。部分声明适用于旧版 LikeCodex。
