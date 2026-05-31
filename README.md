# CodexBar Windows Enhanced

Windows tray usage monitor for AI coding tools, based on the CodexBar ecosystem and extended with cost tracking, provider parity work, and a quieter liquid-glass desktop UI.

This repository builds on two projects:

- [steipete/codexbar](https://github.com/steipete/codexbar), the original macOS CodexBar by Peter Steinberger.
- [Finesssee/Win-CodexBar](https://github.com/Finesssee/Win-CodexBar), the Windows Tauri/Rust port that this work started from.

## Screenshots

<p align="center">
  <img src="screenshot_test.png" width="360" alt="CodexBar tray panel with provider grid, usage windows, and cost tracking">
</p>

<p align="center">
  <img src="extra-docs/images/tray-panel.png" width="280" alt="CodexBar tray panel">
  &nbsp;&nbsp;
  <img src="extra-docs/images/settings-providers.png" width="520" alt="CodexBar provider settings">
</p>

## What This Fork Adds

| Area | Difference |
| --- | --- |
| Codex cost tracking | Keeps the Codex local JSONL scanner, pricing table, `codexbar cost` CLI path, and provider detail cost UI available on Windows. |
| Moonshot / Kimi API | Treats Moonshot / Kimi API as an API-key provider, adds aliases, exposes it in the API Keys catalog, and supports region selection. |
| Windows UI | Applies a minimal Claude-inspired liquid-glass refresh with warm accents, translucent panels, and compact settings surfaces. |
| Release output | Produces a standalone Windows release binary in `release/artifacts/` and records checksum/build notes in `release/BUILD_STATUS.md`. |
| Source hygiene | Keeps Windows docs and release scripts publishable while excluding local build output, logs, `target/`, `node_modules/`, and release artifacts from git. |

## Features

- System tray usage panel with provider grid, provider details, refresh actions, and settings entry.
- Codex usage windows for session, weekly quota, credits, and local cost history where available.
- Cost CLI commands: `codexbar cost -p codex`, `codexbar usage -p codex`, and `codexbar usage -p all`.
- 49 provider catalog entries, including Codex, Claude, Cursor, Gemini, Copilot, Kimi, Moonshot / Kimi API, OpenAI, OpenRouter, DeepSeek, Groq, and more.
- Provider-specific credential management for API keys, cookies, OAuth/CLI flows, and token accounts.
- Windows DPAPI-backed secure storage for app-managed secret files where supported.
- Browser cookie import for supported Chromium/Firefox-family browsers.
- Floating Bar overlay with orientation, opacity, provider filtering, and click-through controls.
- Provider settings search and reorder support.
- Dark/light theme support with a minimal translucent desktop visual style.

## Current Release Artifact

The local release folder contains the latest verified portable binary:

```text
release/artifacts/codexbar-desktop-tauri.exe
```

Current checksum:

```text
SHA256  8E04F877DB1B6271BCB91E3F76484A4290E489BED124C80A52B55824ADD781D3
```

Build metadata and verification notes are in [release/BUILD_STATUS.md](release/BUILD_STATUS.md).

## Quick Start From Source

Prerequisites:

- Windows 10/11
- Rust stable with Cargo
- Visual Studio 2022 Build Tools with the C++ workload
- Node.js and pnpm
- Microsoft Edge WebView2 Runtime

```powershell
git clone <this-repository-url>
cd CodexBar-Windows-Enhanced

cd apps\desktop-tauri
pnpm install --frozen-lockfile
pnpm run build

cd ..\..
cargo test
pnpm --dir apps\desktop-tauri run tauri:build
```

The no-bundle Tauri build writes:

```text
target/release/codexbar-desktop-tauri.exe
```

## Development

```powershell
cd apps\desktop-tauri
pnpm run test
pnpm run build
pnpm run tauri:build
```

For Rust checks from the repository root:

```powershell
cargo check
cargo test
```

If `link.exe` is missing, install Visual Studio Build Tools with the C++ workload and run the build from a shell that has loaded the Visual Studio developer environment.

## Verification Run

The current workspace was checked with:

- `pnpm install --frozen-lockfile`: passed
- `pnpm run test`: 17 files, 67 tests passed
- `pnpm run build`: passed
- `cargo test`: 221 tests passed
- `pnpm run tauri:build`: passed and built `target/release/codexbar-desktop-tauri.exe`

One non-blocking Rust warning remains in the upstream Windows app code: `build_provider_chart_data` is currently unused.

## Provider Coverage

The Windows provider catalog includes:

Codex, Claude, Cursor, Factory, Gemini, Copilot, Antigravity, z.ai, MiniMax, Kiro, Vertex AI, Augment, OpenCode, Kimi, Moonshot / Kimi API, Amp, Warp, Ollama, Azure OpenAI, T3 Chat, OpenRouter, Synthetic, JetBrains AI, Alibaba, Alibaba Token Plan, NanoGPT, Infini, Perplexity, Abacus AI, Mistral, OpenCode Go, Kilo, AWS Bedrock, Codebuff, DeepSeek, Windsurf, Manus, Xiaomi MiMo, Doubao, Command Code, Crof, StepFun, Venice, OpenAI, Grok, ElevenLabs, Deepgram, Groq, and LLM Proxy.

## Privacy

- Provider data stays local unless a provider API must be called for usage retrieval.
- Browser cookie import is opt-in.
- API keys, manual cookies, and token accounts are written through the secure-file layer.
- Diagnostic snapshots are designed to omit raw cookies, API keys, bearer tokens, and OAuth values.

## Credits

This project would not exist without:

- [steipete/codexbar](https://github.com/steipete/codexbar), the original macOS CodexBar and cost-tracking reference.
- [Finesssee/Win-CodexBar](https://github.com/Finesssee/Win-CodexBar), the Windows Tauri/Rust port and provider foundation.

The extra Windows parity and UI work in this fork is layered on top of those projects.

## License

MIT. See [LICENSE](LICENSE).
