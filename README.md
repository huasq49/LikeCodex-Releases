# LikeCodex

Android 手机上的 AI 工作区。闭源发行，仅提供安装包、版本说明和第三方许可。

[下载 2.3.0 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v2.3.0/LikeCodex.apk) · [官网与镜像测速](https://likecodex.tolike.cn/download) · [入门指南](https://likecodex.tolike.cn/docs)

Android 8.0 及以上，ARM64 / x86_64。一个正式签名安装包。

## 本版更新

# LikeCodex 2.3.0

- 在手机上直接执行 Gradle，支持 Kotlin、Jetpack Compose 和 CMake / NDK。APK、AAB 在本机生成、签名并校验。无需额外安装终端或连接电脑。
- 在「设置 → 构建与产物 → Android 工程」选择类型、版本和是否运行单元测试。首次使用请先阅读 Android SDK 许可，允许下载工具和依赖。也可以在工程根目录的内置终端运行 `build apk debug --online` 或 `build aab release --online`。依赖已缓存时省略 `--online`。
- 构建过程显示当前任务。工程变化或编译失败时不会交付旧包。原有单模块 Java、网页和 ZIP 构建继续可用。

## 适用范围

应用内置 PRoot，按需下载 Linux、JDK 17、SDK 35、Gradle 和工具。默认 Gradle 8.13。含 NDK 的项目建议使用 Wi-Fi 并至少预留 12 GB。x86_64 提供 NDK r27c，ARM64 提供社区移植的 NDK r29，CMake 3.22.1。自定义渠道、多分包、其他 SDK / NDK 版本及厂商限制 PRoot 的系统可能不兼容。

仅构建可信工程。项目脚本拥有应用权限，Gradle 离线模式只限制依赖解析。使用设备密钥重新签名，卸载会丢失密钥，不替代已有商店上传密钥。验收使用 Android 37 x86_64 虚拟机，未测试 ARM64 实体机。

## SHA-256

`e3dab501d7cd5efac0435b25ecd3112d61eb4da86d02b664a4b39fe6d3540870`

第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。部分声明适用于旧版 LikeCodex。
