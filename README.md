<div align="center">

<img src="docs/images/icon.svg" alt="github-copilot-zh" width="80" height="80" />

# GitHub Copilot Desktop 中文汉化层

**基于结构白名单与纯人工词典的 GitHub Copilot 桌面端非侵入式内存汉化工具。**

零机器翻译、零外部 API、零生产依赖、绝不修改 `github.exe` 或安装目录文件；按 `Ctrl+C` 或正常重启即刻无损还原。

[![Platform: Windows WebView2](https://img.shields.io/badge/Platform-Windows%20%C2%B7%20WebView2-0078D4?style=flat-square)](https://learn.microsoft.com/microsoft-edge/webview2/)
[![Target: Copilot Desktop 1.4.2](https://img.shields.io/badge/Target-Copilot%20Desktop%201.4.2-1f232b?style=flat-square)](https://github.com/features/copilot)
[![Runtime: Node 22+ & PS 7+](https://img.shields.io/badge/Runtime-Node.js%2022%2B%20%C2%B7%20PS%207%2B-059669?style=flat-square)](#快速开始)
[![Status: Source Preview](https://img.shields.io/badge/Status-Source%20Preview-d97706?style=flat-square)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=flat-square)](LICENSE)

**简体中文** · [English](README.en.md)

[快速开始](#快速开始) · [工作原理与架构](#工作原理与架构) · [翻译范围与边界](#翻译范围与边界) · [安全与排错](#安全说明与故障排除) · [性能采样](#性能设计与采样数据) · [开发与诊断](#开发与诊断) · [Changelog](CHANGELOG.md)

</div>

> [!IMPORTANT]
> **源码预览版（Source Preview）**：汉化层已在运行中的应用上进行部分验证，但普通启动器的完整启动流程尚未端到端测试，翻译覆盖尚不完整。开发目标为 Windows 上使用 WebView2 的 **GitHub Copilot desktop 1.4.2**（不代表全版本兼容；桌面应用、WebView2 DOM 与调试接口可能随时变化）。

---

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>纯人工词典 · 零外部依赖</strong><br />
      不使用机器翻译、不下载模型、不联网、无需 API Key，运行时 <code>0</code> 个 npm 生产依赖。
    </td>
    <td width="50%" valign="top">
      <strong>非侵入式内存覆盖 · 无损还原</strong><br />
      绝不修改 <code>github.exe</code> 或任何磁盘安装文件；按 <code>Ctrl+C</code> 或正常重启应用即刻恢复英文原样。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>严格结构白名单 · 绝不触碰聊天正文</strong><br />
      仅翻译已验证归属的设置页、固定控件与双向关联菜单；对话正文、代码块、思考状态、工具输出、模型名与用户数据全部保持原文。
    </td>
    <td width="50%" valign="top">
      <strong>双重数字签名与回环进程树校验</strong><br />
      连接握手前后双重校验 <code>github.exe</code>（<code>GitHub, Inc.</code>）、<code>msedgewebview2.exe</code>（<code>Microsoft Corporation</code>）、<code>127.0.0.1</code> 独占监听与 <code>http://tauri.localhost</code> Origin。
    </td>
  </tr>
</table>

---

## 快速开始

### 环境要求
- **Windows** + 使用 WebView2 的 **GitHub Copilot desktop**（开发目标版本 `1.4.2`）
- **PowerShell 7+**（`pwsh`）与 **Node.js 22+**（运行时无需 `npm install`）

### 下载或克隆并启动

从 [Releases](https://github.com/YOIMIYA66/github-copilot-zh/releases) 下载 `github-copilot-zh-0.2.0-source.zip`（或克隆仓库），先**保存工作并正常退出 Copilot**（不要强杀进程，也不要关闭系统防护），审阅源码与 [`LICENSE`](LICENSE) 后启动：

```powershell
git clone https://github.com/YOIMIYA66/github-copilot-zh.git
Set-Location .\github-copilot-zh
.\start.cmd
```

- **静默无窗口启动（推荐日常使用）**：双击 `start-silent.vbs`（或建桌面快捷方式），通过 `pwsh -WindowStyle Hidden` 传入 `-Silent` 后台运行，异常时原生弹窗提示。
- **终端窗口启动**：双击 `start.cmd` 或运行 `.\start.ps1`；使用期间请保持终端窗口打开。
- **自定义安装路径**：默认读取 `%LOCALAPPDATA%\Programs\GitHub Copilot\github.exe`，可指定 `-AppPath`：
  ```powershell
  pwsh -NoProfile -File .\start.ps1 -AppPath "D:\CustomPath\GitHub Copilot\github.exe"
  ```
- **停止与还原**：终端按 `Ctrl+C` 即刻卸载内存汉化层并恢复英文；正常退出并从原快捷方式重开 Copilot 即可彻底关闭回环调试端口。

<details>
<summary><strong>让本地 AI 助手协助检查环境与安装（点击展开完整提示词）</strong></summary>

```text
请帮我从以下仓库安装 GitHub Copilot 桌面端界面汉化：
https://github.com/YOIMIYA66/github-copilot-zh。
首先检查 Windows、GitHub Copilot desktop 版本、WebView2、PowerShell 和 Node.js。
阅读该仓库的 README，检查源代码和许可证，并在执行任何操作前确认安装说明和项目 URL。
如实说明未验证或预览版的状态，并告知我应用版本是否尚未验证。请保存我的工作，
不要强制关闭 Copilot、关闭安全防护、泄露凭据或执行未经检查的远程脚本。
只有在我同意安全风险后，才使用仓库中记录的安装入口。
验证设置和已支持的静态界面标签/说明（包括符合所属条件的账户操作菜单、页面控件、Artifacts 状态标签及 Composer 用量弹层固定文案）已翻译；用量弹层的数字/百分比前缀、K/M 计数、Context 实际值和触发器无障碍标签保持不变。聊天正文、工具输出、Thinking / Thought for N seconds、Sent message 行、模型名、其他动态值、Profile 点数用量、第三方市场内容、非白名单自定义筛选名及未验证空状态保持原文。固定模式标签及已验证自动档位仅改显示，不改内部值。同名白名单筛选只改显示，不改保存名称或查询。页脚相对时间/模型信息保留原文，不增加动态值翻译或遍历聊天正文。不要将未实机验证的控件称为完整覆盖。
报告任何失败或不确定之处，并说明如何停止和还原应用。
```

</details>

---

## 工作原理与架构

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/images/architecture-light.png" />
    <img src="docs/images/architecture-light.png" alt="GitHub Copilot for Windows 汉化补丁系统架构与运行流程图" width="100%" />
  </picture>
</p>

<sub>自动适配深色 / 浅色模式 · 本地浏览器可打开 <a href="docs/architecture.html"><code>docs/architecture.html</code></a> 查看完整交互式架构图。</sub>

1. **环境与签名预检（`start.ps1`）**：核验 PowerShell 7+、Node.js 22+、`github.exe` 的 `GitHub, Inc.` 数字签名，确认无运行中的 `github.exe`。
2. **回环调试端口启动（`start.ps1`）**：分配空闲端口，通过临时环境变量 `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` 仅在 `127.0.0.1` 启用 WebView2 远程调试并拉起应用。
3. **两阶段归属与目标校验（`connect.js` / `verify-listener.ps1` / `cdp.js`）**：握手前后双重确认监听独占绑定 `127.0.0.1`、进程为微软签名的 `msedgewebview2.exe` 且属于刚启动的 `github.exe` 进程树，并核验 `http://tauri.localhost` Origin。
4. **按需分批注入与无损还原（`runner.js` / `injection.js` / `overlay.js`）**：仅监听窄范围固定控件根与打开菜单（**不观察聊天正文子树**），通过 `MessageChannel` 分批处理（冷启动预算 `12 ms / 1,200` 节点，交互软预算 `5 ms / 400` 节点）；`Ctrl+C` 时注销并精确还原。

---

## 翻译范围与边界

| 类别 | 核心边界摘要 |
| :--- | :--- |
| **会翻译（白名单精确匹配）** | 设置对话框（含颜色滤镜、仓库设置、会话活动、语音、主题与固定时间范围）、主界面静态侧栏与 Composer 标签、双向关联弹出菜单（模式/模型说明/工具权限/账户/主题/新建会话/会话右键）、已验证 PR/Issue/Automations/扩展中心固定控件、图片标注工具栏、悬停提示、Composer 用量弹层固定标签及反馈对话框固定文案。 |
| **绝不修改（显式排除）** | 对话正文、`Thinking` / `Thought for N seconds`、工具输出、`Sent message …`、消息页脚相对时间与模型信息、代码块（`code`/`pre`）、快捷键（`kbd`）、用户输入/路径/计数、模型名与 `Interactive`/`Plan`/`Autopilot` 选项名、`AI credits used: N%`、第三方市场卡片内容与未验证动态值。 |

<details>
<summary><strong>展开查看 17 项已支持区域、8 项显式排除清单与实机验收边界详情</strong></summary>

### 会翻译明细（结构白名单 + 人工词典）
- **设置对话框**：导航栏、分类标题、选项标签/说明、受支持拆分段落、设置下拉框与操作按钮；颜色滤镜预览 iframe 中 5 个固定状态标签（示例代码与设置值不变）。
- **仓库设置页**：Server-ready 标题/说明、仓库 MCP 空状态、移除仓库提示（预览支持嵌套移除说明布局，不读取或替换仓库名；`serverReadyAction.pattern` 正则/代码不变）。
- **会话活动设置**：`accessibility-announcements` 标题、说明、10 项活动标签及 On/Off（基于 `li[data-subsetting-id]` 归属；聊天实时通知保持英文）。
- **主界面静态控件**：侧栏 `New` / `Pull requests` / `Issues` / `Automations` / `Customize` 及 Composer 顶部 `Background` / `Artifacts` 标签（不观察项目/会话列表）。
- **双向关联弹出菜单**：Composer 模式菜单、模型与推理说明、添加上下文菜单、侧栏账户菜单、主题子菜单、工具权限子菜单（“始终询问 / 辅助模式 / 全部允许”及三条固定说明）。模型/tier 名与账号身份不翻。
- **已验证页面控件**：PR/Issue 页头 H1 与筛选栏精确标签显示映射、Automations 概览与设置自动化编辑器固定标签、Lexical 固定 `data-placeholder`、Accessibility 62 行快捷键描述（键绑定与实时播报不变）；Issues `New issue` 组件标签待实机验收；New automation 与 Skills 搜索不纳入。
- **图片标注工具栏 / 悬停提示 / 用量弹层**：全屏预览工具栏 6 按钮（Arrow / Rectangle / Pencil / Comment / Discard / Save）；侧栏 `Share feedback` / `Settings` 与 Composer `Mode` / `Model & reasoning` 悬停标题叶；Composer 用量弹层固定标签与后缀（数字、百分比、K/M 计数与 Context 值不变）。
- **侧栏分组 / 新建会话 / 语音 / 扩展中心 / 反馈框 / 固定档位与选择器**：Projects / Sessions / Chats 固定叶标签；`sidebar-new-session` 菜单 4 动作与标题；`voice-mode-language` 与麦克风说明；扩展中心 Browse/Installed/Add/Customize H1 与 9 项分类（分类仅过 fixture）；反馈对话框固定占位符与动作叶；模型菜单固定 `balance` / `hydrafusion` / `hydrafusion-max` 档位与会话时间范围预设项；另含 28 条旧版 `experimental-experiments` 兼容词条。

### 实机验收与冲突边界说明
- desktop `1.4.2` 协调实机已验证侧栏 4 项、PR 5 项 / Issue 4 项筛选与 2 处 `Nothing here`、两组主题单选、62 行辅助功能快捷键与 10 行播报、听写与权限菜单 6 项、新建会话菜单 5 项及图片工具栏 6 按钮；部分变体（非 Fusion Effort、Arrow tooltip、分类标签、反馈框与会话右键新译文）仅通过 fixture，尚未全量实机验收。
- 如运行其他汉化工具及其后台伴随进程，请先通过其标准停用入口还原并停止伴随进程后再运行本项目；重复注入不会覆盖已运行的本项目实例。

</details>

---

## 安全说明与故障排除

> [!WARNING]
> **本地调试端口安全提示**：WebView2 调试端口不进行身份验证。启用期间，以当前系统用户身份运行的其他本地进程可能访问或修改应用。请仅在可信设备上使用，用完正常关闭应用。

| 现象 | 原因与处理方式 |
| :--- | :--- |
| **启动提示已有 `github.exe` 进程** | 启动器拒绝附加到已有进程且绝不强杀；请先保存工作并正常退出 Copilot 后重试。 |
| **签名 / 监听进程 / Origin 校验失败** | 任一安全检查未通过时启动器立即安全中止，不会连接未知目标。 |
| **部分标签仍为英文或行为异常** | 目标版本或页面 DOM 结构可能已变；按 `Ctrl+C` 停止并正常重启应用即可还原。 |

---

## 性能设计与采样数据

汉化层旨在尽量避免干扰流式对话，但不构成跨设备的普遍性能承诺。实机诊断附加（Copilot desktop `1.4.2`）显示静置 ~8 秒期间 `settingsScans` / `portalScans` / `chromeScans` / `callbacks` 均为 `+0`，依次开合 4 个菜单共 5 个批次（p95/max `1.40 ms`）。

<details>
<summary><strong>展开查看 WebView2 实机采样与 JSDOM 合成基准（95 项测试通过）</strong></summary>

### 1. WebView2 实机诊断附加样本（单次运行，Overlay 自身计时）
| 采样阶段 | `settingsScans` | `portalScans` | `chromeScans` | `callbacks` | 耗时统计 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 菜单交互前静置（~8s） | `+0` | `+0` | `+0` | `+0` | 无触发 |
| 依次打开并关闭 4 个菜单 | `+0` | `+12` | `+20` | `+23` | 5 批次 p95/max `1.40 ms`（共 `3.60 ms`）；26 回调 p95 `0.30 ms` |
| 菜单交互后静置（~8s） | `+0` | `+0` | `+0` | `+0` | 无触发 |
| 累计总计（含初始 4 次根扫描） | `0` | `12` | `24` | `26` | — |

### 2. JSDOM 合成基准（`npm run benchmark`，v0.2.0 单次运行）
- **5,000 聊天节点、1,000 次更新（设置关闭/打开）**：设置/弹层/固定界面扫描与回调全为 `0`（`234.15 / 374.34 ms`）。
- **项目/会话文字及 Chats 计数各 1,000 次更新、外部卡片 1,000 次更新、新建会话仓库文字 1,000 次更新**：扫描与回调全为 `0`。
- **1,201 设置元素首次翻译**：`591.41 ms`；1,000 次标签更新 200 批次（p95 `5.73 ms` / max `6.39 ms`）。
- 全量单元测试 **95 项通过**（`npm test`）。JSDOM 基准非 WebView2 渲染实测，仅用于回归守门。

</details>

---

## 开发与诊断

<details>
<summary><strong>展开查看项目目录结构、单元测试与开发者诊断附加命令</strong></summary>

```text
github-copilot-zh/
├── start-silent.vbs / start.cmd / start.ps1   # 静默/控制台启动入口与签名预检
├── docs/                                      # 架构文档、交互式 HTML 与双主题图
├── src/
│   ├── runner.js / connect.js / verify-listener.ps1  # CDP 生命周期与两阶段进程树校验
│   ├── cdp.js / injection.js / overlay.js            # 零依赖 CDP 客户端与白名单 DOM 覆盖层
│   ├── dictionary.js / diagnose.js                   # 纯人工词典与隐私安全诊断工具
└── test/                                             # 8 组单元测试 + benchmark.js
```

```powershell
# 仅开发测试需要安装 jsdom
npm install
npm test
npm run benchmark

# 诊断附加模式（仅限用户同意且目标已开启回环调试端口）
$app = Get-CimInstance Win32_Process -Filter "ProcessId=$appPid"
node .\src\diagnose.js install $port $appPid $app.ExecutablePath
node .\src\diagnose.js status  $port $appPid $app.ExecutablePath
node .\src\diagnose.js stop    $port $appPid $app.ExecutablePath
```

`status` 仅返回扫描/回调计数与最近 512 条耗时样本，**绝不返回任何页面文本、账号详情、路径或输入值**。

</details>

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
