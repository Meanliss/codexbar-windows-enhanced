# CodexBar Windows Enhanced v0.32.0-enhanced.1

First public enhanced Windows release for this fork.

## Highlights

- Windows build based on `Finesssee/Win-CodexBar`.
- Credits and lineage documented for both `steipete/codexbar` and `Finesssee/Win-CodexBar`.
- Codex local cost tracking is available through the Rust scanner, CLI, provider detail UI, and charts.
- Moonshot / Kimi API is treated as an API-key provider with aliases and region selection.
- UI refreshed with a minimal Claude-inspired liquid-glass style.
- README rewritten with screenshots, features, differences, build instructions, and verification notes.

## Included Assets

- `codexbar-desktop-tauri.exe`
- `codexbar-desktop-tauri.exe.sha256`

## Verification

- `pnpm install --frozen-lockfile`: passed
- `pnpm run test`: passed, 17 test files / 67 tests
- `pnpm run build`: passed
- `cargo test`: passed, 221 tests
- `pnpm run tauri:build`: passed

## Known Notes

- This release publishes the portable executable built locally.
- The installer workflow remains in the source tree, but this release upload is the portable binary and checksum only.
- One non-blocking Rust warning remains in existing Windows app code: `build_provider_chart_data` is unused.
