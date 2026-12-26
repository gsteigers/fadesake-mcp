# Fadesake MCP Server & Agent Skill

[![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP%202025--03--26-blue)](https://fadesake.com/developers)
[![Tools](https://img.shields.io/badge/MCP%20Tools-19-brightgreen)](https://fadesake.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Deciding whether to spend a weekend building a tool? Ask your coding assistant to find requests from people who need it, check what existing tools cover, and suggest a small test before you commit. [Fadesake](https://fadesake.com) brings public sources into Claude Code, Codex CLI, Cursor, Antigravity and other MCP clients.

The [hosted MCP server](https://fadesake.com/mcp) offers **19 tools**. You can use **16 without signing in**. The **3 workspace tools** require sign-in. This repository contains connection settings and a portable Agent Skill.

---

## Quick start

Use the Streamable HTTP endpoint **`https://fadesake.com/mcp`**. You can try the public tools without an API key.

### Claude Code
```bash
claude mcp add --transport http fadesake https://fadesake.com/mcp
```

### OpenAI Codex CLI
```bash
codex mcp add fadesake --url https://fadesake.com/mcp
```

### Cursor (1-Click Install)
[Install Fadesake MCP in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=fadesake&config=eyJ1cmwiOiJodHRwczovL2ZhZGVzYWtlLmNvbS9tY3AifQ==)

### `.mcp.json` (Cursor / Antigravity / Claude Desktop / Generic MCP Client)
```json
{
  "mcpServers": {
    "fadesake": {
      "type": "http",
      "url": "https://fadesake.com/mcp"
    }
  }
}
```

### Install the Portable Agent Skill (`SKILL.md`)
```bash
npx skills add gsteigers/fadesake-mcp
```
Or fetch directly from Fadesake:
```bash
curl -fsSL https://fadesake.com/fadesake-skill.md
```

---

## What your agent can do

### Research and planning (7 public tools)

| Tool | What it does |
| --- | --- |
| `list_breakthrough_connections` | Pairs new capabilities from GitHub, Hugging Face and arXiv with signs of demand such as feature requests, recalls and public contracts. Separates observations from ideas to test. |
| `discover_opportunities` | Searches 21 briefs, 8 ideas for work outside software, 12 tool combinations and 34 workflows. Includes open GitHub request counts where available. |
| `inspect_building_blocks` | Looks up 45 building blocks, including libraries, models, APIs and datasets. Check SPDX licenses, cost, limitations and GitHub activity. |
| `audit_project_stack` | Checks a dependency list or the text of a `package.json` or `pyproject.toml` against the catalog for license terms, advisories, archived projects and OpenSSF Scorecard ratings. Packages outside the catalog are marked as unchecked. |
| `generate_build_brief` | Builds a 13-section plan around your budget, experience and time. Choose `json`, `markdown`, `prd`, `agent`, `cursor` or `lovable`. |
| `list_builder_showcases` | Shows reviewed projects, what their builders tried and what they learned. |
| `draft_showcase_link` | Prepares a prefilled showcase link for you to review. You decide whether to publish. |

### Attention and sources (9 public tools)

| Tool | What it does |
| --- | --- |
| `resolve_topic` | Finds a Wikidata QID and an English Wikipedia article for a topic. |
| `get_attention_brief` | Shows when attention peaked, the score on a 0–100 scale and how long it took to fall by half. Includes Method v2.0.1 results and Markdown, APA and BibTeX citations. |
| `list_trending_surges` | Ranks widely read English Wikipedia articles by their biggest rise in views over five days. |
| `get_investigative_radar` | Flags bursts of Wikipedia edits and sudden shifts in attention for closer review. |
| `compare_topics` | Compares two to four topics on the same 0–100 scale by calendar date or relative to each peak. |
| `list_domain_divergences` | Finds changes and gaps in sampled data such as federal spending, Treasury rates, building permits and clinical trials. |
| `get_claim_ledger` | Compares claims with readings 7, 30 and 90 days later. A missing reading leaves the claim unresolved. |
| `get_source_alpha` | Compares publication times for stories covered by at least three outlets and counts headlines about payroll revisions. |
| `evaluate_living_memo` | Checks whether current readings meet the decision threshold in a saved memo. |

### Personal workspace (3 tools that require sign-in)

Sign in through your MCP client or supply a workspace access token in the `X-Workspace-Token` header.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_my_briefing` | `workspace:read` | Summarizes changes in topics you follow, related ideas and active event subscriptions. |
| `check_my_watchlist` | `workspace:read` | Lists your saved topics, ideas, building blocks, alerts and webhook subscriptions. |
| `save_to_watchlist` | `workspace:write` | Saves a topic, idea or building block. Saving the same item replaces it. At capacity (50 topics or 100 other items), saving a new item removes an existing one to make room. |

### Native MCP Prompts (4)

- `find_weekend_build` — Rank 3 evidence-backed weekend MVP options by domain, budget, and skills.
- `red_team_my_idea` — Skeptical co-founder audit separating observed evidence from unverified assumptions.
- `compare_stack_licenses` — Side-by-side SPDX license, commercial-safety, cost, and telemetry comparison table.
- `plan_validation_test` — Non-leading Mom-Test interview guide + 48-hour falsifiable validation experiment.

### Native MCP Resources (4 + 2 Templates)

- `fadesake://breakthroughs/today` — Today's live Supply × Demand collisions
- `fadesake://vertical-signals/today` — Today's public-API vertical highlights & weekly shifts
- `fadesake://stack/catalog` — Full 45-block catalog with SPDX licenses & telemetry
- `fadesake://briefs/catalog` — Index of all briefs, verticals, tech combos, and demand workflows
- `fadesake://stack/{slug}` — Single building block dossier
- `fadesake://briefs/{id}` — Full 13-section Build Brief JSON

---

## Example Prompts to Try in Claude Code / Cursor / Codex

- *"Use Fadesake to check today's cross-feed Supply × Demand breakthroughs and recommend one weekend tool I can build on a $0 tier."*
- *"Red-team my idea for an offline clinic FDA recall monitor using Fadesake's `red_team_my_idea` prompt and verify licenses for `openfda-api`, `duckdb-wasm`, and `cloudflare-workers-d1`."*
- *"Call `generate_build_brief` for `sec-filing-risk-diff` in `agent` format tailored for a solo TypeScript developer with a weekend budget."*

---

## Discovery Endpoints & Specs

- **MCP Endpoint:** `POST https://fadesake.com/mcp` (Discovery manifest: `GET https://fadesake.com/mcp`)
- **MCP Server Card:** `https://fadesake.com/.well-known/mcp/server-card.json`
- **Registry Descriptor:** `https://fadesake.com/.well-known/mcp.json`
- **Agent Skill:** `https://fadesake.com/fadesake-skill.md`
- **LLMs Index:** `https://fadesake.com/llms.txt`
- **OpenAPI 3.1:** `https://fadesake.com/api/openapi.json`
- **Interactive Playground & Self-Serve API Keys:** `https://fadesake.com/developers`

## Attribution & Licensing

All files in this companion repository are MIT-licensed. Live data surfaced by the remote server attributes its primary public sources (GitHub, openFDA, ClinicalTrials.gov, USAspending.gov, US Treasury Fiscal Data, Seattle Open Data, arXiv, Hugging Face, Wikimedia / Wikidata CC0, and The GDELT Project).
