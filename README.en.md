<div align="center">

<img src="docs/images/icon.svg" alt="github-copilot-zh" width="80" height="80" />

# GitHub Copilot Desktop UI in Chinese

**Non-invasive, in-memory Chinese localization overlay for GitHub Copilot Desktop powered by a strict structural allowlist and a hand-written dictionary.**

Zero machine translation, zero external APIs, zero production npm dependencies, and never touches `github.exe` or installed files — press `Ctrl+C` or restart normally for instant restoration.

[![Platform: Windows WebView2](docs/images/badges/platform-windows-webview2.svg)](https://learn.microsoft.com/microsoft-edge/webview2/)
[![Target: Copilot Desktop 1.4.2](docs/images/badges/target-copilot-desktop-1-4-2.svg)](https://github.com/features/copilot)
[![Runtime: Node 22+ & PS 7+](docs/images/badges/runtime-node-js-22-ps-7.svg)](#quick-start)
[![Status: Source Preview](docs/images/badges/status-source-preview.svg)](CHANGELOG.md)
[![License: MIT](docs/images/badges/license-mit.svg)](LICENSE)

[简体中文](README.md) · **English**

[Quick Start](#quick-start) · [Architecture](#how-it-works--architecture) · [Scope & Boundaries](#translation-scope--boundaries) · [Security](#security--troubleshooting) · [Metrics](#performance--sample-metrics) · [Development](#development--diagnostics) · [Changelog](CHANGELOG.md)

</div>

> [!IMPORTANT]
> **Source Preview**: The overlay has been partially verified in a running app, but the normal launcher has not been tested end to end and coverage is incomplete. The development target is **GitHub Copilot desktop 1.4.2** on Windows with WebView2 (not a full compatibility claim; the app, DOM, and debug interface may change without notice).

> **Russian Settings preview**: The existing supported Settings surface can use hand-written Russian translations; other supported UI remains Chinese. Chat content, code, tool output, model names, and dynamic or user-provided data remain outside the translation scope. This has not been validated against Copilot Desktop 1.8.0.

---

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Hand-Written Dictionary · Zero External Calls</strong><br />
      No machine translation, no model downloads, no API keys, and <code>0</code> npm production dependencies at runtime.
    </td>
    <td width="50%" valign="top">
      <strong>Non-Invasive In-Memory Overlay</strong><br />
      Never modifies <code>github.exe</code> or installation files on disk; press <code>Ctrl+C</code> or restart normally to restore everything cleanly.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Strict Structural Allowlist · Never Touches Chat</strong><br />
      Translates only verified Settings, static chrome, and bidirectionally owned popups; chat transcripts, code, Thinking labels, tool output, model names, and user data remain untouched.
    </td>
    <td width="50%" valign="top">
      <strong>Dual Signature &amp; Loopback Process Verification</strong><br />
      Validates <code>github.exe</code> (<code>GitHub, Inc.</code>), <code>msedgewebview2.exe</code> (<code>Microsoft Corporation</code>), exclusive <code>127.0.0.1</code> binding, process ancestry, and <code>http://tauri.localhost</code> origin before and after handshake.
    </td>
  </tr>
</table>

---

## Quick Start

### Requirements
- **Windows** + **GitHub Copilot desktop** with WebView2 (target version `1.4.2`)
- **PowerShell 7+** (`pwsh`) and **Node.js 22+** (no `npm install` needed to run)

### Download or Clone & Launch

Grab `github-copilot-zh-0.2.0-source.zip` from [Releases](https://github.com/YOIMIYA66/github-copilot-zh/releases) (or clone the repo). **Save your work and exit Copilot normally** before running (never force-kill Copilot or disable OS security), review the source and [`LICENSE`](LICENSE), then run:

```powershell
git clone https://github.com/YOIMIYA66/github-copilot-zh.git
Set-Location .\github-copilot-zh
.\start.cmd
```

- **Silent windowless launch (recommended)**: Double-click `start-silent.vbs` (or pin a Desktop shortcut) to launch via `pwsh -WindowStyle Hidden` with `-Silent` and native error popups.
- **Console launch**: Double-click `start.cmd` or run `.\start.ps1`; keep the terminal open while using Copilot.
- **Custom install path**: Defaults to `%LOCALAPPDATA%\Programs\GitHub Copilot\github.exe`; override via `-AppPath`:
  ```powershell
  pwsh -NoProfile -File .\start.ps1 -AppPath "D:\CustomPath\GitHub Copilot\github.exe"
  ```
- **Stop & restore**: Press `Ctrl+C` in the terminal to unload the overlay and restore English immediately; exit Copilot normally and launch from its regular shortcut to remove the loopback debug port.

<details>
<summary><strong>Prompt for an AI assistant to inspect &amp; install safely</strong></summary>

```text
Help me install the GitHub Copilot desktop UI translation from
https://github.com/YOIMIYA66/github-copilot-zh.
First check Windows, my GitHub Copilot desktop version, WebView2, PowerShell,
and Node.js. Read that repository's README, review its source and license, and
confirm the installation instructions and project URL before executing
anything. Treat an unverified or pre-release version as such and tell me if
the app version has not been validated. Save my work, and do not force-close
Copilot, disable security, expose credentials, or execute an unreviewed remote
script. Follow the repository's documented installation entry point only if I
approve the security risks. Verify that Settings and supported static UI labels/descriptions (including an
account action menu only when its ownership conditions are met) are translated;
chat messages, tool output, Thinking/status labels, and model names remain
unchanged. Keep Thinking / Thought for N seconds and Sent message lines in
English. The supported Composer usage popover may translate its fixed labels and
suffixes only; preserve all numeric/percentage prefixes, K/M counts, Context values,
and its accessibility label. Keep other dynamic values, the Profile credit-usage row,
external marketplace content, custom filter names outside the exact whitelist and
unrelated empty states unchanged. Whitelisted same-name custom filters may change
display only, never their saved name or query. Validate new
page controls only within the README's verified scopes. Translate the supported Artifacts status chip, but do not translate
Artifacts text appearing in message bodies. Message-footer relative time and
model labels are not supported in this preview because their DOM ownership has
not been verified; leave them unchanged and do not scan the transcript to find
them. Do not claim controls without live verification are fully covered. Report any failure or
uncertainty and explain how to stop and restore the app.
```

</details>

---

## How It Works & Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/images/architecture-light.png" />
    <img src="docs/images/architecture-light.png" alt="GitHub Copilot for Windows Localization Architecture and Lifecycle" width="100%" />
  </picture>
</p>

<sub>Adapts automatically to light/dark themes · Open <a href="docs/architecture.html"><code>docs/architecture.html</code></a> locally for the interactive diagram.</sub>

1. **Pre-flight & Signature Check (`start.ps1`)**: Verifies PowerShell 7+, Node.js 22+, the `GitHub, Inc.` Authenticode signature on `github.exe`, and confirms no `github.exe` instance is already running.
2. **Loopback Debug Launch (`start.ps1`)**: Allocates an ephemeral loopback port and launches `github.exe` with `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` bound strictly to `127.0.0.1`.
3. **Two-Stage Process & Target Verification (`connect.js` / `verify-listener.ps1` / `cdp.js`)**: Validates before `/json/list` and again after WebSocket open that the port is exclusively bound on `127.0.0.1` by a `Microsoft Corporation`-signed `msedgewebview2.exe` descending from the launched `github.exe` PID, and checks the `http://tauri.localhost` page origin.
4. **Scoped Injection & Clean Restore (`runner.js` / `injection.js` / `overlay.js`)**: Observes narrow fixed-control roots and owned open menus only (**never observes the chat transcript subtree**), using `MessageChannel` batching (`12 ms / 1,200` nodes cold start; `5 ms / 400` nodes soft interactive budget); `Ctrl+C` deregisters and restores all tracked nodes cleanly.

---

## Translation Scope & Boundaries

| Category | Boundary Summary |
| :--- | :--- |
| **Translated (Allowlist + Exact Dictionary)** | Settings dialog (incl. Color filters iframe badges, Repository settings, Session activity, Voice, Themes, and fixed session time-window choices), static sidebar & Composer labels, bidirectionally verified menus (Mode / Model details / Tool permissions / Account / Theme / New Session / Session context menu), verified PR/Issue/Automations/Extensions Center controls, Image annotation toolbar, verified hover tooltips, Composer usage popover fixed labels, and Feedback dialog fixed copy. |
| **Untouched (Explicitly Excluded)** | Chat transcripts, `Thinking` / `Thought for N seconds`, tool output, `Sent message …`, message-footer relative time & model labels, code (`code`/`pre`), shortcuts (`kbd`), user inputs/paths/counts, model names & `Interactive`/`Plan`/`Autopilot` menu items, `AI credits used: N%`, third-party marketplace cards, and unverified dynamic values. |

<details>
<summary><strong>Expand detailed 17-area scope, 8-area exclusion list, and live acceptance notes</strong></summary>

### Translated Surfaces
- **Settings & Subpages**: Navigation, section headers, titles/descriptions, verified listboxes/buttons; Color filters 5 sample-status iframe badges; Repository settings (server-ready, MCP empty state, removal notice without touching repo names or `serverReadyAction.pattern`); Session activity (`li[data-subsetting-id]`, 10 labels + On/Off); Voice settings (`voice-mode-language`); Themes (`System/Light/Dark`); `sessions-cli-sessions` fixed `Last 3/7/14/30/90/180/360 days` choices; plus 28 independently authored legacy `experimental-experiments` entries.
- **Static Chrome & Menus**: Sidebar `New` / `Pull requests` / `Issues` / `Automations` / `Customize`, Composer `Background` / `Artifacts`, Projects/Sessions/Chats section leaves; bidirectionally verified Composer mode/model/context menus, sidebar account/theme menus, tool-permissions submenu (`始终询问` / `辅助模式` / `全部允许` + 3 fixed descriptions), `sidebar-new-session` menu, fixed auto-tier labels (`Standard`/`High`/`Max` on `balance`/`hydrafusion`/`hydrafusion-max`), and Session context menu preview.
- **Verified Page Controls & Overlays**: PR/Issue H1 & exact filter-label display mappings (`Authored by me`, `Assigned to me`, `Involves me`, `Review requests`, `Done`, `Created by me`, `Mentioning me`, and verified `Nothing here`), Automations overview/setup labels, Lexical `data-placeholder`, 62 Accessibility shortcut descriptions, fullscreen Image annotation 6-button toolbar, verified hover tooltip leaves, Composer usage popover fixed labels/suffixes (preserving numbers/percentages/K/M/Context), Extensions Center controls, and Feedback dialog preview.

### Live Acceptance & Conflict Notes
- Coordinated live checks on desktop `1.4.2` verified the 4 sidebar items, 5 PR / 4 Issue filter labels + 2 `Nothing here` captions, both Theme radiogroups, 62 Accessibility shortcut rows + 10 announcements, dictation guidance, 6 permission-menu strings, 5 New Session menu labels, and the 6 annotation buttons. Several variants (non-Fusion Effort, Arrow hover tooltip, category filters, Feedback dialog, Session context menu, and `New issue` component label) are fixture-tested and pending full live acceptance.
- Stop any other localization tool and its background companion via its standard stop command before running this overlay. Evaluating injection while an existing instance is active does not replace it.

</details>

---

## Security & Troubleshooting

> [!WARNING]
> **Local Debugging Port Notice**: The WebView2 debugging port is unauthenticated; other processes running under your user account may inspect or modify the app while debugging is active. Use only on trusted machines and exit normally when finished.

| Symptom | Cause & Resolution |
| :--- | :--- |
| **Existing `github.exe` process reported** | The launcher never kills or attaches to running instances. Save your work, exit Copilot normally, and retry. |
| **Signature, listener, or origin check fails** | Safety checks fail closed immediately without connecting to unknown targets or terminating the app. |
| **Labels remain English or behave unexpectedly** | App version or DOM markup may have changed. Press `Ctrl+C` and restart Copilot normally. |

---

## Performance & Sample Metrics

Designed to avoid observing streaming chat, without guaranteeing zero overhead on every device. In a live diagnostic attachment on Copilot desktop `1.4.2`, idle ~8 s windows triggered `+0` scans/callbacks, and opening/closing 4 menus triggered 5 batches (p95/max `1.40 ms`).

<details>
<summary><strong>Expand WebView2 live sample &amp; JSDOM synthetic benchmark (95 tests passing)</strong></summary>

### 1. Live WebView2 Diagnostic Sample (single run, internal overlay timing)
| Window | `settingsScans` | `portalScans` | `chromeScans` | `callbacks` | Timing |
| :--- | :---: | :---: | :---: | :---: | :--- |
| ~8 s idle before menus | `+0` | `+0` | `+0` | `+0` | None |
| Open & close 4 menus once | `+0` | `+12` | `+20` | `+23` | 5 batches p95/max `1.40 ms` (`3.60 ms` total); 26 callbacks p95 `0.30 ms` |
| ~8 s idle after menus | `+0` | `+0` | `+0` | `+0` | None |
| Cumulative (incl. 4 root scans) | `0` | `12` | `24` | `26` | — |

### 2. Synthetic JSDOM Benchmark (`npm run benchmark`, v0.2.0 single run)
- **5,000 chat nodes, 1,000 updates (Settings closed/open)**: `0` scans, `0` callbacks (`234.15 / 374.34 ms`).
- **Project/session/Chats text (3,000 updates), external cards (1,000 updates), New Session repo text (1,000 updates)**: `0` scans, `0` callbacks.
- **1,201 Settings elements initial pass**: `591.41 ms`; 1,000 label updates across 200 batches (p95 `5.73 ms` / max `6.39 ms`).
- **95 unit tests** passing (`npm test`). Synthetic JSDOM metrics are regression guards, not real WebView2 rendering benchmarks.

</details>

---

## Development & Diagnostics

<details>
<summary><strong>Expand repository layout, unit tests, and diagnostic attachment CLI</strong></summary>

```text
github-copilot-zh/
├── start-silent.vbs / start.cmd / start.ps1   # Windowless & console launchers + signature check
├── docs/                                      # Architecture HTML & dark/light diagrams
├── src/
│   ├── runner.js / connect.js / verify-listener.ps1  # CDP lifecycle & two-stage process check
│   ├── cdp.js / injection.js / overlay.js            # Zero-dep CDP client & allowlist overlay
│   ├── dictionary.js / diagnose.js                   # Hand-written dictionary & privacy-safe CLI
└── test/                                             # 8 unit test suites + benchmark.js
```

```powershell
# jsdom is development-only for unit tests & benchmarks
npm install
npm test
npm run benchmark

# Diagnostic attachment (only with explicit consent on an already-debuggable loopback port)
$app = Get-CimInstance Win32_Process -Filter "ProcessId=$appPid"
node .\src\diagnose.js install $port $appPid $app.ExecutablePath
node .\src\diagnose.js status  $port $appPid $app.ExecutablePath
node .\src\diagnose.js stop    $port $appPid $app.ExecutablePath
```

`status` returns only scan/callback counters and up to 512 timing samples — **never page text, account details, paths, or user input**.

</details>

---

## License

Released under the [MIT License](LICENSE).
