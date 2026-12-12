# LikeCodex

闭源 Android 通用 Agent。此仓库仅发布安装包、更新说明和第三方许可声明。

[下载 1.0.0 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v1.0.0/LikeCodex.apk) · [备用下载](https://likecodex.tolike.cn/download/LikeCodex.apk)

一个安装包，支持 ARM64 / x86_64，最低 Android 8.0。正式签名发布，自动从 GitHub 获取签名更新信息，比较原站、官网及镜像线路并校验下载文件。

## 本版更新

- 官网与管理后台上线，版本、内容、权限与审计由实际服务管理。
- 下载与更新自动测速，失败切换，核对 SHA-256 和签名。
- 弹窗按内容收缩，长内容可滚动；保留原配色和主体布局。
- 角色可分别选择模型，未配置则使用当前模型；保留各自过程、审批和消息。
- 项目向量知识库、条件监控和预先确认的固定命令。
- 既有 DOCX / XLSX / PPTX 部分编辑与支持范围内的公式计算。
- 内置 llama.cpp / whisper.cpp 引擎，导入匹配模型后可离线运行；独立语音合成与视频生成接口。

模型权重不随 APK 提供。在线模型、向量、音视频服务需要自行配置可用接口及账户；完整 Linux / Python / Node / JDK / Android SDK 未随包提供。复杂 Office 功能、平台专有协议、企业系统连接器及不同真机环境仍需适配或验收。

73 项单元测试通过，Lint 无错误；手机原生交互及真实核心工具回读已验证，不能等同于所有模型或实际场景均已验收。

## 完整性

SHA-256：`c254d5f508328571ec6c25721b335fbdf5369c875db3b7d6159cdfcfe3ec8a19`

自有应用代码闭源。OpenAI Codex 及其他第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。本应用与 OpenAI 无官方关联。
