<p align="center">
  <img src="assets/banner.png" alt="Valx AI" width="100%" />
</p>

# Valx AI

"Siri AI Rewrite for Windows" - Lightweight AI system-wide writing assistant.  
Runs out of the box using the **`Valx - Writing Daemon`** cloud model for proofreading, rewriting, and tone checks, with optional offline `llama.cpp` local model support.

> **(NOTE: None of your Data is retained / sold to train AI models - the model is hosted by our trusted partners at Cloudflare).**

## Highlights

- **Default cloud engine:** Powered by the **`Valx - Writing Daemon`** cloud model — zero local model weights bundled and no local inference process running by default.
- **Optional local models (`llama.cpp`):** Turned off completely in default settings. Enable **Settings → Enable Local Models (llama.cpp)** from the tray menu anytime if you prefer running local GGUF models from Hugging Face instead of cloud.
- **Inline Mica overlay:** Auto-detects focused Windows text inputs or opens via `Ctrl+Shift+Space` / `Alt+Shift+R` to proofread, analyze tone, or rewrite (`Polished`, `Friendly`, `Concise`, `Direct`).
- **Local HTTP API harness:** Exposes `http://127.0.0.1:8585/v1` (`/health`, `/v1/models`, `/v1/chat/completions`, `/v1/rewrite`, `/v1/analyze`).

## Installation

### Windows (Available Now)

1. Download `ValxAI-win64.zip` from the [Releases](https://github.com/natededforver/Valx-AI/releases/latest) page.
2. Extract the zip archive to any folder.
3. Run `Valx AI.exe` — it starts directly in the system tray using the **`Valx - Writing Daemon`** cloud model.
4. Click inside any text input box to reveal the overlay icon, or press `Ctrl+Shift+Space` / `Alt+Shift+R`.

> Right-click the **Valx AI** tray icon to toggle **Settings → Enable Local Models (llama.cpp)** (for local Hugging Face GGUF models) or **Settings → Start with Windows**.

### Linux (Coming Soon)

Linux support is not yet available. Installation instructions and builds for Linux will be posted here when released.

## License

Free for personal, non-commercial use. Modifying the software or using it commercially requires a paid license. See [LICENSE](LICENSE) for details.

For commercial licensing, contact `mfc3wnkdo@mozmail.com`.
