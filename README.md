<p align="center"><img src="assets/SessionBridge.png" alt="会话同步应用图标" width="104"></p>

<h1 align="center">会话同步 · Session Bridge</h1>
<p align="center">在一个 AI 客户端开启对话，到另一个客户端从原处接着聊。</p>
<p align="center">
  <a href="#下载安装">下载安装</a> · <a href="#快速开始">快速开始</a> · <a href="#兼容性">兼容性</a> · <a href="#会话数据在哪里">会话数据</a>
</p>

## 下载安装

| 系统 | 下载 | 最低要求 |
| --- | --- | --- |
| macOS | [下载 DMG](https://github.com/DesmondYh/session-bridge/releases/download/v1.4.1/SessionBridge-1.4.1-macOS-universal.dmg) | macOS 14，Apple 芯片或 Intel |
| Windows | [下载 Setup.exe](https://github.com/DesmondYh/session-bridge/releases/download/v1.4.1/SessionBridge-1.4.1-Windows-x64-Setup.exe) | Windows 10 22H2 或 Windows 11，x64 |

在 [GitHub Releases](https://github.com/DesmondYh/session-bridge/releases) 查看版本说明和 SHA-256 校验文件。安装包附带运行环境。要同步的 AI 客户端请提前安装。

1.4.1 是预览版。macOS 应用使用临时签名，尚未经过 Apple 公证。Windows 安装包尚无发布者签名，SmartScreen 可能显示未知发布者提示。[Apple 公证说明](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) · [Microsoft SmartScreen 说明](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)

- **macOS**：打开 DMG，把「会话同步」拖到「应用程序」。
- **Windows**：运行 Setup.exe，从开始菜单打开「会话同步」。应在本机账户下安装。

<p align="center"><img src="assets/app-preview.png" alt="macOS 版「会话同步」的界面示例" width="900"></p>
<p align="center">截图为 1.4.0。1.4.1 顶部的按钮名为「同步全部」。</p>

## 快速开始

1. 打开「会话同步」，刷新本机会话列表。
2. 点「同步全部」，将 Codex、Claude Code 和 Antigravity 现有的本地会话互相补齐。此按钮执行一次，后台开关关闭时也可以使用。
3. 如果只想转移部分会话，选中会话，指定目标并点「导入」。
4. 要持续同步已有会话和新问答，开启「后台双向同步」。关闭主窗口后仍会继续，登录系统时会恢复。

在 macOS 上，把一条 Codex 会话导入 Antigravity 后，可以从 Antigravity 侧栏继续聊天。后台把已保存的文字问答补回 Codex 原来的会话。客户端仍占用会话时，状态栏会提示等待原因。

| 功能 | 用法 |
| --- | --- |
| 同步全部 | 一次同步三个客户端的全部可读历史，已有对应会话时补齐缺少的文字问答。 |
| 选中导入 | 指定一个来源、一个目标和要导入的会话 |
| 后台同步 | 发现新会话并同步新问答，已有会话保持各自的原生 ID |
| 重复导入 | 复用已导入的会话，保留后续消息 |
| ChatGPT 历史 | 从官方导出的 ZIP 或会话 JSON 文件手动导入 |

## 兼容性

| 客户端 | macOS | Windows |
| --- | --- | --- |
| Codex | 双向后台同步。手动导入到 Codex 时可打开接手草稿。 | 双向同步，需能从本机启动 Codex CLI。 |
| Claude Code | 本地项目会话双向同步。 | 本地项目会话双向同步。 |
| Antigravity | Apple 芯片版 2.36.0 的已验证构建支持侧栏导入和双向同步。追加已有会话需等 Antigravity 完全退出。 | 2.36.0 x64 的已验证构建支持侧栏导入和双向同步。追加已有会话同样要等待客户端退出。其他兼容构建可读取本地会话。 |
| ChatGPT | 从官方账户导出文件手动导入。 | 从官方账户导出文件手动导入。 |

Windows 安装和客户端互通在 Wine 隔离环境验证。macOS 在 Apple 芯片上验证，Intel 运行环境通过 Rosetta 验证。

同步范围为用户和助手的文字问答。目标客户端占用原会话文件时，应用会标记该项待同步。客户端空闲后可以重按「同步全部」，或由已开启的后台任务重试。编辑或回退已同步的旧消息可能产生冲突，应用会保留各端记录并显示待处理状态。

## 会话数据在哪里

同步数据和会话关联保存在这台电脑。每个目标仍使用自己的原生会话目录。应用导入已保存的文字，无需向 AI 发送消息。两套安装包分别适配 macOS 和 Windows，本版本的同步发生在同一台电脑上。

- macOS 默认资料库在 `~/Library/Application Support/Agent Bridge Archive/library`。已有安装会沿用之前选择的资料库位置。若 macOS 限制后台访问外置盘上的同步索引，可在窗口内点一次「同步全部」，由应用根据访问权限接续同步索引。
- Windows 资料库在 `%LOCALAPPDATA%\SessionBridge`。

## 反馈

请在 [Issues](https://github.com/DesmondYh/session-bridge/issues) 提供系统版本、AI 客户端版本、同步方向和应用内错误文字。贴图前可将个人会话标题、目录和消息内容打码。
