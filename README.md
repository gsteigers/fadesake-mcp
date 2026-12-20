# Fadesake MCP Server & Agent Skill

[![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP%202025--03--26-blue)](https://fadesake.com/developers)
[![Tools](https://img.shields.io/badge/MCP%20Tools-15%20Free-brightgreen)](https://fadesake.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Connect **Claude Code**, **Codex CLI**, **Cursor**, **Antigravity**, or any MCP-compatible AI coding agent directly to [**Fadesake**](https://fadesake.com) — a free, zero-login discovery and opportunity intelligence platform backed by live public data (GitHub feature requests, openFDA recalls, ClinicalTrials.gov, USASpending NAICS shifts, municipal permits, US Treasury rates, arXiv + code, Hugging Face, Wikimedia, and GDELT).

Instead of asking an LLM to brainstorm generic startup ideas from pre-trained weights, your coding agent queries observed public signals, verifies SPDX licenses and technical limits across 45 curated building blocks, stress-tests assumptions, and generates customized 13-section Build Briefs & starter kits.

---

## Quick Start (Zero API Key Required)

Remote Streamable HTTP endpoint: **`https://fadesake.com/mcp`**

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

## What Your Agent Gets

### Builder Intelligence Tools (6)

| Tool | What it does |
| --- | --- |
| `list_breakthrough_connections` | Surfaces deterministic **Supply × Demand breakthroughs** pairing newly observed capabilities (Hugging Face models, arXiv preprints with code, emerging repos, lab updates) with live demand signals (GitHub requests, openFDA, ClinicalTrials, USASpending, permits, Treasury). Strictly separates observed signals from hypotheses. |
| `discover_opportunities` | Searches 21 Opportunity Briefs, 8 non-devtools Vertical Opportunities (Healthcare, Finance, Climate, Legal, Media) hydrated with live public API data, 12 Tech Combinations, and 9 live GitHub Demand Workflows. |
| `inspect_building_blocks` | Queries 45 verified open-source repos, local AI models, free public APIs, datasets, and tools with **SPDX licenses**, commercial-safety flags, cost ceilings, known limitations, and daily GitHub telemetry. |
| `generate_build_brief` | Generates a customized 13-section Build Brief in `json`, `markdown`, `prd`, `agent` (Claude Code/Codex), `cursor`, or `lovable` format tailored to experience, budget, available time, and target runtime. |
| `list_builder_showcases` | Inspects reviewed community builds, tech stacks, validation results, and lessons learned. |
| `draft_showcase_link` | Maps local repo dependencies to canonical Fadesake `/stack` slugs and generates a pre-filled, human-reviewable `https://fadesake.com/showcase?submit=1&...` URL (never auto-publishes without human confirmation). |

### Attention Physics & Primary-Source Verification Tools (9)

| Tool | What it does |
| --- | --- |
| `resolve_topic` | Resolves free-text queries to canonical Wikidata QIDs and English Wikipedia articles. |
| `get_attention_brief` | Returns a deterministic Method v2.0.0 dossier (0–100 peak score, peak date, post-peak half-life in days, verdict, and Markdown/APA/BibTeX citations). |
| `list_trending_surges` | Live surging topics on English Wikipedia with 5-day surge velocity multiples and beat tags. |
| `get_investigative_radar` | Sub-hour Wikipedia editor swarms and abandoned Memory Hole shockwaves. |
| `compare_topics` | Head-to-head attention comparison across 2–4 Wikidata QIDs (by date or peak-aligned decay). |
| `list_domain_divergences` | Sampled changes in federal obligations, Treasury rates, clinical trials, papers without linked code, and archived repos. |
| `get_claim_ledger` | Prospective claim & outcome ledger (+7/+30/+90d checkpoints and official revision pickup audits). |
| `get_source_alpha` | 7-day outlet lead-time and revision-coverage leaderboard. |
| `evaluate_living_memo` | Verifies whether a staked `#memo=...` decision threshold has tripped against current primary-source readings. |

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
