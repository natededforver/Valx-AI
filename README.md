<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png" />
    <img src="assets/banner.png" alt="Valx AI — System-wide AI Writing Assistant for Windows" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/natededforver/Valx-AI/releases/latest">
    <img src="https://img.shields.io/github/v/release/natededforver/Valx-AI?style=for-the-badge&color=e4e4e7&labelColor=141416&label=Download" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-27272a?style=for-the-badge&labelColor=141416" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Built%20with-Rust%20%2B%20Direct2D-27272a?style=for-the-badge&labelColor=141416" alt="Built with Rust" />
  <img src="https://img.shields.io/badge/Privacy-Zero%20Data%20Retention-27272a?style=for-the-badge&labelColor=141416" alt="Zero Data Retention" />
</p>

<h3 align="center">
  System-Wide AI Proofreading, Rewriting & Tone Assistant for Windows
</h3>

<p align="center">
  Bring an <strong>Apple Intelligence Writing Tools</strong> &amp; <strong>Siri AI Rewrite</strong> experience to every text box on Windows — no browser extensions, no bloated Electron runtime, and no API keys required.
</p>

<p align="center">
  <a href="https://github.com/natededforver/Valx-AI/releases/latest/download/ValxAI-win64.zip"><strong>Download Portable ZIP (Windows x64)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/natededforver/Valx-AI/releases/latest">Release Notes</a>
  &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a>
</p>

---

> **(NOTE: None of your Data is retained / sold to train AI models - the model is hosted by our trusted partners at Cloudflare).**

## Why Valx AI?

Most AI writing tools lock you into a browser tab, a paid subscription, or heavy background apps. **Valx AI** runs quietly in your Windows system tray as a native pure-Rust binary (`~1.2 MB` executable) and works directly inside **any Windows app** — browsers, Discord, Slack, Microsoft Teams, Outlook, Notion, VS Code, Notepad, and desktop chat apps.

- **Zero setup out of the box:** Powered by the **`Valx - Writing Daemon`** cloud model by default — no multi-hundred-megabyte weights bundled and no background inference server running unless you want one.
- **Illuminated inline selection:** Automatically highlights the active **Selection**, **Line**, **Paragraph**, or **Full Text** with a translucent glow so you always see exactly what will be rewritten.
- **One-click replace:** Proofread or rewrite in place without breaking your flow or copying and pasting between tabs.

## Features

| Feature | Details |
| :--- | :--- |
| **Proofread** | Fixes spelling, grammar, capitalization, and punctuation while keeping your exact voice. |
| **Rewrite Tones** | **Polished** (natural & clear), **Friendly** (casual, informal, like texting a friend), **Concise** (short & crisp), and **Direct** (confident, zero fluff). |
| **How Does This Sound?** | Instant tone, clarity, and phrasing check before you hit send. |
| **Smart Scope Control** | Automatically targets your highlighted **Selection**, or cycle between **Line**, **Paragraph**, and **All**. |
| **Native Windows 11 Mica UI** | Hardware-accelerated Direct2D + DirectComposition overlay that adapts to Windows Light & Dark mode. |
| **Optional Offline Mode (`llama.cpp`)** | Turned off completely by default. Enable **Settings → Enable Local Models (llama.cpp)** anytime to search, download, and run local GGUF models from Hugging Face completely offline. |
| **Local HTTP API** | Optional OpenAI-compatible local harness at `http://127.0.0.1:8585/v1` (`/health`, `/v1/models`, `/v1/chat/completions`, `/v1/rewrite`, `/v1/analyze`). |

## Quick Start

### Windows (Available Now)

1. Download **`ValxAI-win64.zip`** from the **[Latest Release](https://github.com/natededforver/Valx-AI/releases/latest)**.
2. Extract the archive to any folder.
3. Launch **`Valx AI.exe`** — it starts silently in the Windows system tray powered by the **`Valx - Writing Daemon`** cloud model.
4. Click or highlight text inside any Windows input box to reveal the floating star icon, or press **`Ctrl+Shift+Space`** / **`Alt+Shift+R`**.

### Shortcuts & Tray Controls

| Action | How |
| :--- | :--- |
| Open Writing Overlay | Hover the floating star icon or press `Ctrl+Shift+Space` / `Alt+Shift+R` |
| Change Target Scope | Click the scope pill (`✦ Selection` / `✦ Line` / `✦ Para` / `✦ All`) |
| Switch Tone | Pick **Polished**, **Friendly**, **Concise**, or **Direct** right inside the rewrite card |
| Apply Text | Click **✓ Replace** to update in-place or **Copy** to copy to clipboard |
| Launch at Startup | Right-click tray icon → **Settings → Start with Windows** |
| Offline Local Models | Right-click tray icon → **Settings → Enable Local Models (llama.cpp)** |

### Linux (Coming Soon)

Linux support is not yet available. Installation instructions and builds for Linux will be posted here when released.

## Privacy

- Cloud requests use the **`Valx - Writing Daemon`** cloud model with **zero data retention** — your writing is never stored or sold to train AI models.
- Need 100% air-gapped offline execution? Enable **Settings → Enable Local Models (llama.cpp)** from the tray menu to run GGUF models locally on your own hardware.

## License

Free for personal, non-commercial use. Modifying the software or using it commercially requires a paid license. See [LICENSE](LICENSE) for details.

For commercial licensing, contact `mfc3wnkdo@mozmail.com`.
