# Windows Upstream Parity Notes

This working copy was created from `Finesssee/Win-CodexBar` and checked against
`steipete/codexbar`.

## Cost tracking

The Windows codebase already contains the CodexBar cost-tracking path:

- Local JSONL scanner: `rust/src/cost_scanner.rs`
- Shared pricing table: `rust/src/core/cost_pricing.rs`
- CLI entry point: `rust/src/cli/cost.rs`
- Provider detail UI: `apps/desktop-tauri/src/surfaces/settings/providers/sections/CostSection.tsx`
- Cost charts: `apps/desktop-tauri/src/surfaces/settings/providers/sections/charts/CostHistoryChart.tsx`

The local scanner follows the upstream CodexBar behavior by reading Codex
session JSONL logs and calculating input, cached-input, and output token cost.

## Added parity work

- Moonshot / Kimi API is now treated as an API-key provider instead of a
  cookie/web provider.
- The `moonshot`, `moonshot-api`, and `moonshot api` aliases resolve to the
  Moonshot / Kimi API provider.
- Moonshot / Kimi API now appears in the API Keys UI catalog.
- The provider detail pane exposes Moonshot region choices:
  `auto`, `international`, and `china`.
- Saved provider region is passed into backend fetches, with `MOONSHOT_REGION`
  and `MOONSHOT_API_REGION` still supported as environment fallbacks.

## Naming differences checked

- Upstream `openai` maps to the Windows `openaiapi` provider.
- Upstream `moonshot` maps to the Windows `kimik2` provider after this change.
- Upstream `combined` is an aggregate view, not a standalone Windows provider.
