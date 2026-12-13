# LikeCodex

闭源 Android 通用 Agent。此仓库仅发布安装包、更新说明和第三方许可声明。

[下载 1.2.2 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v1.2.2/LikeCodex.apk) · [镜像下载与测速](https://likecodex.tolike.cn/download)

一个安装包，支持 ARM64 / x86_64，最低 Android 8.0。正式签名发布，自动从 GitHub 获取签名更新信息，比较 GitHub 原站及镜像线路并校验下载文件。

## 本版更新

# LikeCodex 1.2.2

- 应用图标更换为已选定的 C 方案：从 Like 的 L 和 Codex 的 C 融合成切角合字，采用白底深黑。
- 同步应用内品牌标记、官网、管理后台及浏览器标签图标，保持几何与线宽一致。
- 适配 Android 普通、自适应和单色主题图标，保留圆形遮罩下的安全留白。

本版仅更新品牌图形及其背景样式，业务功能和操作流程沿用 1.2.1。使用相同正式签名，可覆盖升级；安装包仍直接由 GitHub 与镜像线路下载，不经官网服务器中转。

模型权重不随 APK 提供。在线模型、向量、音视频服务需要自行配置可用接口及账户；完整 Linux / Python / Node / JDK / Android SDK 未随包提供。复杂 Office 功能、平台专有协议、企业系统连接器及不同真机环境仍需适配或验收。

109 项单元测试通过，Lint 无错误。界面与功能实测范围以各版验证记录为准；第三方在线模型质量及不同真机环境仍需实测。

## 完整性

SHA-256：`fba14bba0371145487180411b147fc400a6418160b890f23f40436aabcdc8070`

自有应用代码闭源。OpenAI Codex 及其他第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。本应用与 OpenAI 无官方关联。
