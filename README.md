<div align="center">

<img src="assets/SessionBridge.png" alt="Session Bridge Logo" width="96" />

# Session Bridge · 会话同步

**跨 AI 客户端的本地会话桥接与双向同步工具**

在一个 AI 客户端开启对话，到另一个客户端从原处接着聊——无需复制粘贴，无需重复喂上下文，完全本地运行。

[![Release](https://img.shields.io/github/v/release/DesmondYh/session-bridge?include_prereleases&style=flat-square&color=111111&label=Release)](https://github.com/DesmondYh/session-bridge/releases)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-111111?style=flat-square)](https://github.com/DesmondYh/session-bridge/releases)
[![Clients](https://img.shields.io/badge/Clients-Codex%20%C2%B7%20Claude%20Code%20%C2%B7%20Antigravity%20%C2%B7%20DeepSeek%20Harness-262626?style=flat-square)](#客户端兼容矩阵)
[![Downloads](https://img.shields.io/github/downloads/DesmondYh/session-bridge/total?style=flat-square&color=374151&label=Downloads)](https://github.com/DesmondYh/session-bridge/releases)
[![Local Storage](https://img.shields.io/badge/Storage-Local-1f2937?style=flat-square)](#数据与隐私)

[下载安装](#下载安装) · [核心特性](#核心特性) · [快速开始](#快速开始) · [兼容矩阵](#客户端兼容矩阵) · [数据与隐私](#数据与隐私) · [常见问题](#常见问题)

<br />

<img src="assets/app-preview.png" alt="Session Bridge macOS 应用主界面预览" width="920" />

<sub>macOS 实机截图 · 3840 × 2160 · 示例会话</sub>

</div>

---

## 为什么需要 Session Bridge？

日常开发常在 **Codex**、**Claude Code**、**Antigravity**、**DeepSeek Harness** 和 **ChatGPT** 之间切换，但各客户端的会话记录相互隔离，换工具往往意味着重新整理背景、复制长对话或丢失上下文。

**Session Bridge（会话同步）** 在本机建立统一的轻量索引库，把多个 AI 客户端的文字对话直接打通：
- **随时切换工具**：在 Codex 聊到一半的任务，导入 Antigravity 或 Claude Code 后直接从侧栏继续。
- **不中断既有习惯**：各客户端继续使用自己的原生目录与原生会话 ID，不绑架工作流。
- **统一续聊**：在 macOS 1.6.0 中，可在同一个窗口切换 Codex 和 Antigravity，直接发下一条消息。应用会自动带上相关历史。

---

## 核心特性

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔄 一键同步全部</h3>
      <p>点击顶部「同步全部」，一次性合并 Codex、Claude Code、Antigravity 与已安装的 DeepSeek Harness 的本机可读历史。已有对应会话时自动增量补齐缺失的文字问答，无需开启后台即可按需执行。</p>
    </td>
    <td width="50%" valign="top">
      <h3>🎯 精细选中导入</h3>
      <p>支持按来源筛选、关键词或会话 ID 检索，勾选单条或多条记录指定目标客户端精准导入；重复导入同一会话时自动复用原目标记录，保留后续新消息。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ 后台双向同步</h3>
      <p>开启「后台双向同步」后，关闭主窗口仍持续在后台发现新会话并补齐新问答，登录系统时自动恢复。例如将 Codex 会话导入 Antigravity 续聊后，新内容会补回原 Codex 会话。</p>
    </td>
    <td width="50%" valign="top">
      <h3>📦 ChatGPT 历史导入</h3>
      <p>支持直接读取 OpenAI 官方导出的 ZIP 压缩包或 <code>conversations.json</code>，将历史对话归档到本机资料库，并进一步导入到其他 AI 编程客户端中继续使用。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ 占用保护与冲突保留</h3>
      <p>当目标客户端正在占用原会话文件时，自动标记为「待同步」并在空闲后重试；若多端同时编辑或回退旧消息，保留各端记录并提示待处理，避免覆盖丢数据。</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔒 本机资料库</h3>
      <p>会话记录、索引与映射保存在本机。归档和导入直接处理本地记录。在统一续聊窗口里发送消息时，所选 Agent 会收到当前问题和交接所需的历史。</p>
    </td>
  </tr>
</table>

---

## 下载安装

安装包内置应用的运行环境。请先安装需要连接的 AI 客户端。

| 平台 | 最新公开下载 | 系统要求 | 安装方式 |
| :--- | :--- | :--- | :--- |
| **macOS 1.6.0** | [**下载 macOS Universal DMG**](https://github.com/DesmondYh/session-bridge/releases/download/v1.6.0/SessionBridge-1.6.0-macOS-universal.dmg) | macOS 14.0+（Apple Silicon / Intel） | 打开 DMG，拖入「应用程序」 |
| **Windows 1.5.0** | [**下载 Windows x64 Setup.exe**](https://github.com/DesmondYh/session-bridge/releases/download/v1.5.0/SessionBridge-1.5.0-Windows-x64-Setup.exe) | Windows 10 22H2 / Windows 11（x64） | 运行安装程序，从开始菜单启动 |

> [!NOTE]
> **预览版签名与校验说明**
> - 可在 [GitHub Releases](https://github.com/DesmondYh/session-bridge/releases) 查看完整更新说明与 `SHA256SUMS.txt` 校验文件。
> - 两个平台目前均为公开预览版。macOS 使用临时签名且尚未经过 Apple 公证，Windows 安装包尚无发布者签名。首次打开时系统可能提示未知开发者。 [Apple 公证说明](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) · [Microsoft SmartScreen 说明](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)
> - Windows 安装包建议在当前本机账户下安装，以便读写当前用户的客户端会话目录。

---

## 快速开始

```mermaid
flowchart LR
    A["Codex"] <--> L[("本地统一资料库<br/>Session Bridge")]
    B["Claude Code"] <--> L
    C["Antigravity"] <--> L
    E["DeepSeek Harness"] <--> L
    D["ChatGPT 官方导出<br/>ZIP / JSON"] --> L
```

1. **刷新列表**：启动「会话同步」，自动载入本机已归档的会话记录。
2. **全量补齐**。macOS 选顶部「更多操作 → 同步全部客户端」，Windows 点「同步全部」。
3. **按需迁移**。macOS 可在会话详情导入单条会话，也可勾选多条后点「批量导入」。Windows 从「导入」选择来源和目标。
4. **统一续聊**。macOS 选中一条 Codex 或 Antigravity 会话，点「统一续聊」，选择 Agent 后发送下一条消息。本机需要可用且已登录的 Codex 和 Antigravity CLI（`agy`）。

### 操作模式一览

| 操作 | 适用场景 | 行为说明 |
| :--- | :--- | :--- |
| **同步全部** | 首次整理或手动补齐全部历史 | 单次扫描已安装的兼容客户端的全部可读历史，对已关联会话补齐缺失文字问答 |
| **选中导入** | 只想把某几条对话带去另一个工具 | 指定来源、目标与勾选条目，精准导入 |
| **后台双向同步** | 多工具并行开发、无缝切换 | 后台持续监听新增会话与新问答，各端保持各自原生会话 ID |
| **重复导入** | 会话已导入过、需要补同步新内容 | 自动复用既有映射记录，保留后续消息而不产生重复条目 |
| **ChatGPT 导入** | 迁移网页端历史对话 | 选择官方导出 ZIP 或 `conversations.json` 文件手动归档 |
| **统一续聊（macOS）** | 在同一个会话里切换 Codex 和 Antigravity | 自动把交接所需的文字历史随下一条问题发送给所选 Agent |

---

## 客户端兼容矩阵

| 客户端 | macOS | Windows | 说明 |
| :--- | :--- | :--- | :--- |
| **Codex** | ✅ 双向后台同步 | ✅ 双向同步 | macOS 手动导入到 Codex 时支持打开接手草稿；Windows 需能从本机启动 Codex CLI |
| **Claude Code** | ✅ 本地项目双向同步 | ✅ 本地项目双向同步 | 直接读写本机项目会话记录 |
| **Antigravity** | ✅ 侧栏导入 & 双向同步 | ✅ 侧栏导入 & 双向同步 | 已在 `2.36.0`（macOS Apple Silicon / Windows x64）验证；向已有会话追加消息需等待 Antigravity 完全退出 |
| **DeepSeek Harness** | 本地会话导入与双向同步 | 本地会话导入与双向同步 | 写入需要第 4 版会话存储。官方客户端 `0.2.2-rc.5` 已通过会话恢复测试。 |
| **ChatGPT** | 📥 文件手动导入 | 📥 文件手动导入 | 支持官方账户导出的 ZIP 与 JSON 文件 |

> [!IMPORTANT]
> **同步范围与边界**
> - **仅同步文字问答**：同步内容为用户与助手的对话文本，不包含二进制附件或私有工具运行态。
> - **文件占用处理**：目标客户端正在写入原会话时，应用会将其标记为待同步并在客户端空闲后重试（也可手动重按「同步全部」）。
> - **分歧保护**：如果在多端同时编辑或回退已同步的旧消息，应用不会强制覆盖，而是保留各端记录并显示待处理状态。
> - **验证环境**：macOS 版本在 Apple Silicon 实测，Intel 环境经 Rosetta 验证；Windows 安装与互通流程在 Wine 隔离环境验证。

---

## 数据与隐私

资料库和会话关联保存在本机。使用统一续聊发消息时，应用通过所选 Agent 的已登录客户端发送当前问题和交接所需的历史。模型用量计入该账号。

- **macOS 默认资料库**：`~/Library/Application Support/Agent Bridge Archive/library`（若此前已选定外置盘或其他目录，应用会自动沿用原位置）。
- **Windows 默认资料库**：`%LOCALAPPDATA%\SessionBridge`。

---

## 常见问题

<details>
<summary><strong>怎样在 DeepSeek Harness 里打开导入的会话？</strong></summary>

先让 DeepSeek Harness 保存一条本机会话，应用即可识别第 4 版会话存储。导入后在 Harness 的项目会话列表里打开对应条目。未关联工作区的会话可在未分组列表里找到，列表没有更新时可刷新。原会话被 Harness 占用时，关闭该会话后即可写回。应用默认读取 `~/.dsh`，也支持本机的 `DSH_HOME`。 [DeepSeek Harness 官方仓库](https://github.com/deepseek-ai/deepseek-harness)

</details>

<details>
<summary><strong>macOS 提示“无法验证开发者”或应用已损坏怎么办？</strong></summary>

macOS 预览版使用临时签名，尚未公证。若首次启动时 macOS 阻止打开，请在「系统设置 → 隐私与安全性」中查看此应用。

</details>

<details>
<summary><strong>为什么向 Antigravity 已有会话追加消息时提示等待？</strong></summary>

Antigravity 运行时会锁定其本地会话存储，为避免写坏客户端状态，向已存在的 Antigravity 会话追加新消息需等待 Antigravity 完全退出（`⌘Q`）；退出现有进程后，后台同步或手动点击「同步全部」会自动完成补齐。

</details>

<details>
<summary><strong>macOS 外置盘上的资料库在后台无法自动同步怎么办？</strong></summary>

macOS 可能会限制后台进程访问外置卷。若状态栏提示权限受限，打开应用主窗口手动点击一次「同步全部」，应用会在获得前台访问权限后自动接续同步索引。

</details>

<details>
<summary><strong>支持跨电脑（例如 macOS 与 Windows 之间）云同步吗？</strong></summary>

当前版本的资料库和会话同步均在**同一台电脑内**运行。

</details>

---

## 反馈与支持

遇到兼容性或同步问题时，欢迎前往 [GitHub Issues](https://github.com/DesmondYh/session-bridge/issues) 提交反馈，并尽量附上：
1. 操作系统版本（macOS / Windows 及架构）
2. 相关 AI 客户端版本号与同步方向（例如 `Codex → Antigravity`）
3. 应用状态栏或弹窗中的具体提示文字（截图前请注意遮盖个人会话标题、项目路径与敏感消息内容）

<div align="center">
  <br />
  <sub>如果 Session Bridge 帮你在多个 AI 客户端之间省下了重复搬运上下文的时间，欢迎点一颗 ⭐ Star 支持。</sub>
</div>
