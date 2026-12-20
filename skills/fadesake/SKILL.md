---
name: fadesake
description: Discover evidence-backed product opportunities, cross-feed Supply x Demand breakthroughs, verify open-source/API SPDX licenses and limits, generate tailored 13-section Build Briefs, and draft Builder Showcase submissions using Fadesake's free remote MCP server.
---

# Fadesake Builder Intelligence Skill

Connect to Fadesake's free remote MCP server at `https://fadesake.com/mcp` (Streamable HTTP JSON-RPC 2.0, no API key required for public reads).

## Quick Setup
- **Claude Code:** `claude mcp add --transport http fadesake https://fadesake.com/mcp`
- **Codex CLI:** `codex mcp add fadesake --url https://fadesake.com/mcp`
- **Skills CLI:** `npx skills add gsteigers/fadesake-mcp`
- **MCP Server Card:** `https://fadesake.com/.well-known/mcp/server-card.json`
- **Cursor / Antigravity / `.mcp.json`:**
  ```json
  { "mcpServers": { "fadesake": { "type": "http", "url": "https://fadesake.com/mcp" } } }
  ```

## Recommended Builder Workflow
1. **Spot cross-feed breakthroughs & real demand first** — Call `list_breakthrough_connections` (or read `fadesake://breakthroughs/today`) to find Supply × Demand collisions where new models, arXiv+code papers, or emerging repos meet live demand, and `discover_opportunities` (or `fadesake://vertical-signals/today`) to inspect GitHub requests, openFDA recalls, ClinicalTrials.gov updates, USASpending NAICS jumps, Seattle permits, Treasury yields, and curated briefs.
2. **Verify licenses & technical limits before choosing a stack** — Call `inspect_building_blocks` (`commercial_only: true`, `include_telemetry: true`) to verify SPDX licenses, free-tier limits, known caveats, and recent GitHub release/license shifts.
3. **Stress-test assumptions** — Use MCP prompt `red_team_my_idea` or `plan_validation_test` to separate observed evidence from hypotheses and design a 48-hour falsifiable validation check.
4. **Generate an actionable specification** — Call `generate_build_brief` (`format: "agent"` or `"json"`) tailored to the builder's experience, budget, available time, and build format.
5. **Close the loop when shipped** — Call `draft_showcase_link` with the project's real dependencies and milestones to produce a pre-filled `https://fadesake.com/showcase?submit=1&...` review URL for the human builder to verify and submit.

## Core Principles
- Always separate observed public data from generated hypotheses.
- Preserve source links, timestamps, and SPDX license attribution.
- Never auto-publish showcase submissions without human review.
