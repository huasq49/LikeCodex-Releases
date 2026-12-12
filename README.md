# LikeCodex

闭源 Android 通用 Agent。此仓库仅发布安装包、更新说明和第三方许可声明。

[下载 0.10.0 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v0.10.0/LikeCodex.apk) · [备用下载](https://likecodex.tolike.cn/download/LikeCodex.apk)

一个安装包，支持 ARM64 / x86_64，最低 Android 8.0。当前采用调试签名，为开发测试版。

## 本版更新

- 弹窗按内容收缩，长内容可滚动；保留原配色和主体布局。
- 角色可分别选择模型，未配置则使用当前模型；保留各自过程、审批和消息。
- 项目向量知识库、条件监控和预先确认的固定命令。
- 既有 DOCX / XLSX / PPTX 部分编辑与支持范围内的公式计算。
- 内置 llama.cpp / whisper.cpp 引擎，导入匹配模型后可离线运行；独立语音合成与视频生成接口。

模型权重不随 APK 提供。在线模型、向量、音视频服务需要自行配置可用接口及账户；完整 Linux / Python / Node / JDK / Android SDK 未随包提供。复杂 Office 功能、平台专有协议、企业系统连接器及不同真机环境仍需适配或验收。

71 项单元测试通过，Lint 无错误；手机原生交互及真实核心工具回读已验证，不能等同于所有模型或实际场景均已验收。

## 完整性

SHA-256：`229a397d9e3f73b1edfad8fae17638c637d48d3b6fb808403eb1b79f80ace6a3`

自有应用代码闭源。OpenAI Codex 及其他第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。本应用与 OpenAI 无官方关联。
