# LikeCodex

闭源 Android 通用 Agent。此仓库仅发布安装包、更新说明和第三方许可声明。

[下载 1.1.1 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v1.1.1/LikeCodex.apk) · [镜像下载与测速](https://likecodex.tolike.cn/download)

一个安装包，支持 ARM64 / x86_64，最低 Android 8.0。正式签名发布，自动从 GitHub 获取签名更新信息，比较 GitHub 原站及镜像线路并校验下载文件。

## 本版更新

更换 LikeCodex 图标：以 L、C 合成简单的圆角几何字形，沿用深色底与白色标记。

- 桌面图标提供独立前景、背景和单色图层，适配圆形、圆角方形及 Android 主题图标。
- 登录、引导与关于页统一采用新标记，应用内标记随浅色 / 深色主题自动调整对比色。
- 图形为原创矢量路径，不依赖字体或外部图标库；提供 SVG 和透明 PNG 导出。

沿用正式签名，可覆盖升级 1.1.0；下载与更新仍由客户端直接连接 GitHub 或镜像。

模型权重不随 APK 提供。在线模型、向量、音视频服务需要自行配置可用接口及账户；完整 Linux / Python / Node / JDK / Android SDK 未随包提供。复杂 Office 功能、平台专有协议、企业系统连接器及不同真机环境仍需适配或验收。

89 项单元测试通过，Lint 无错误；连续两轮真实核心执行、等待反馈和停止任务通过本机模型测试服务验证。第三方在线模型质量及不同真机环境仍需实测。

## 完整性

SHA-256：`80fb64241ff736e7ba2b6cd2204d1423c09c53ab5d13b4e2410a9119d15c83c4`

自有应用代码闭源。OpenAI Codex 及其他第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。本应用与 OpenAI 无官方关联。
