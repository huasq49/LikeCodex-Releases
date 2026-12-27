# LikeCodex

Android 手机上的 AI 工作区。闭源发行，仅提供安装包、版本说明和第三方许可。

[下载 2.2.3 APK](https://github.com/huasq49/LikeCodex-Releases/releases/download/v2.2.3/LikeCodex.apk) · [官网与镜像测速](https://likecodex.tolike.cn/download) · [入门指南](https://likecodex.tolike.cn/docs)

Android 8.0 及以上，ARM64 / x86_64。一个正式签名安装包。

## 本版更新

# LikeCodex 2.2.3

- 对话使用内置 OpenAI Codex 0.159.3。模型按项目获取可用工具和技能，减少无关提示与重复输出。
- 精简聊天字号和操作明细。任务、命令和交付的文件保留在对应轮次。
- 文件卡支持 Markdown、HTML、SVG 和图片预览。可切换源码、刷新并返回原目录。
- 模型渠道支持 likeAIPro，换密钥后可重新获取模型。具体可用模型以接口返回为准。
- 构建记录可查进度、异常和校验结果。中断后可核对原记录，避免重复打包。
- 修复密钥输入框的密码遮罩和并发任务切换时的重复通知。点击通知返回相应会话。

## 已知限制

- likeAIPro 已验证官网公布的接口地址和未登录时的鉴权响应。由于没有测试密钥，本版未验证该平台带密钥的对话和工具调用。真实流式对话和工具调用已通过 Qwen 模型验证。
- 手机端支持打包 ZIP 和离线网页 APK。原生 Android 工程的 APK、AAB 目前只能在电脑端构建，手机端可以预览配置、检查环境和校验已有产物。

适用于 Android 8.0 及以上，支持 ARM64 和 x86_64。建议直接覆盖安装以保留本地项目和会话。模型调用需要自行配置接口。

## SHA-256

`cc602eaf8f5614cb8d522d5eb08f04f7092f1edbed70fe9e0e92f694f9a3543a`

第三方组件保留各自许可，见 THIRD-PARTY-NOTICES。部分声明适用于旧版 LikeCodex。
