# LikeCodex

Android 手机上的 AI 工作区。闭源发行，仅提供安装包、版本说明和第三方许可。

[下载 2.4.0 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v2.4.0/LikeCodex.apk) · [官网与镜像测速](https://likecodex.tolike.cn/download) · [入门指南](https://likecodex.tolike.cn/docs)

Android 8.0 及以上，ARM64 / x86_64。一个正式签名安装包。

## 本版更新

# LikeCodex 2.4.0

- 在对话里描述想做的单页应用，选择「创建应用」。模型生成 Kotlin / Compose 界面，LikeCodex 创建 Gradle 工程并依次构建 APK 和 AAB。文件卡片可查看、另存和分享，源码留在手机工作区。
- 支持按需加入 C++ / JNI。首次使用需确认工具许可并联网下载依赖，建议连接 Wi-Fi。含 NDK 的项目建议预留至少 12 GB。
- 简化对话和任务面板，减少控件边框。改进旧版 ARM64 模拟器的 Java 内存配置、构建错误提示和交付前的文件检查。

## 验证范围

Android x86_64 虚拟机已在开发构建中完成无预置缓存的单页示例，验证了两份文件的签名、交付及 APK 启动。ARM64 虚拟机本轮已完成工具下载和 Kotlin 编译，测试在 DEX 阶段停止，尚未验证该架构的 APK、AAB 交付。未测试 ARM64 真机。本次对话示例未启用 JNI。

请仅构建可信项目。脚本以应用权限运行。构建使用本机密钥签名，卸载会丢失密钥。AAB 用于分发，不能直接安装。

## SHA-256

`965f46fee7a48409d1ea35a03314ca59725219a958168b076481af317a751d8b`

第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。部分声明适用于旧版 LikeCodex。
