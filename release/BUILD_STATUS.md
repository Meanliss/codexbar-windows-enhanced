# CodexBar Windows Enhanced Release

Build date: 2026-05-31

## Artifacts

- `artifacts/codexbar-desktop-tauri.exe`
  - Size: 21,943,808 bytes
  - SHA256: `8E04F877DB1B6271BCB91E3F76484A4290E489BED124C80A52B55824ADD781D3`
- `artifacts/codexbar-desktop-tauri.exe.sha256`
  - ASCII checksum file for GitHub release upload.
- `artifacts/frontend-dist/`
  - Production Vite output copied from `apps/desktop-tauri/dist`.

## Toolchain

- Rust/Cargo: `cargo 1.96.0`, `rustc 1.96.0`
- Rust target: `stable-x86_64-pc-windows-msvc`
- PNPM installed through winget.
- Visual Studio 2022 Build Tools with C++ workload installed through winget.

## Verification

- `pnpm install --frozen-lockfile`: pass
- `pnpm run test`: pass, 17 test files / 67 tests
- `pnpm run build`: pass
- `cargo check`: pass after loading Visual Studio build environment
- `cargo test`: pass, 221 tests
- `pnpm run tauri:build`: pass, built `target/release/codexbar-desktop-tauri.exe`

## Logs

Build and setup logs are stored in `logs/`.
