# Persona Coverage — Claude Code Plugin

A Claude Code skill that runs a 7-phase persona × vehicle coverage matrix for a DTC brand and surfaces gaps in the creative portfolio.

The methodology mines voice-of-customer signal (Reddit, Amazon reviews, YouTube comments) to derive Jobs-to-be-Done personas, pulls Meta Ad Library corpora for the brand and its competitive set, classifies every unique creative by vehicle, and produces a ranked top-10 gap analysis with brief seeds.

Built and proven on a real DTC supplement brand (107+ ads across the brand + 17 competitors).

## What you get

When the skill triggers, it produces a dated working folder at `brands/<your-brand-slug>/persona-coverage/YYYY-MM-DD/` containing:

- `00-scope.md` — audience, market, time window, SKU scope (confirm before mining)
- `01-competitive-set.md` — tiered Direct / Adjacent / Job-Adjacent competitive set
- `02-voc-raw.md` — ≥1,000 verbatim quotes with source URLs
- `03-personas.md` + `03-personas-scored.md` — JTBD personas with the 4 forces (push/pull/anxiety/habit) and Reach × Urgency × Brand-fit composite scores
- `04-ad-corpus/<brand>.json` — deduplicated ad corpora per brand
- `05-coverage-matrix.md` — **the main artifact**: persona rows × vehicle columns, cell counts, color flags
- `06-gap-analysis.md` — **top 10 gaps** ranked by `persona score × competitor triangulation strength`, each with a 2-sentence brief seed
- `06-vehicle-taxonomy.md` — locked vehicle column list with corpus examples
- `99-summary.md` — what got done, what's flagged, top 3 to ship

## Prerequisites

- **Claude Code** with plugin support
- **MCP: `ad-library`** — required for Meta Ad Library queries. The skill calls `mcp__ad-library__meta-search-ads` and `mcp__ad-library__analyze-creatives`. Install this MCP before running the skill.
- **Brand context files** in your working directory at `brands/<your-slug>/brand-book.md` (required) and optionally `brands/<your-slug>/products.md`, `brands/<your-slug>/customer-research/voice-of-customer.md`.

## Install

In your Claude Code session:

```
/plugin marketplace add hartticus/persona-coverage
/plugin install persona-coverage@growth-tools
```

Then restart Claude Code (or run `/plugin reload`).

## Use

Once installed, just describe what you want in natural language. The skill triggers on phrases like:

- "Run persona coverage for `<brand-slug>`"
- "Build a coverage matrix for `<brand-slug>`"
- "Do a gap analysis on `<brand-slug>`'s creative portfolio"
- "Audit `<brand-slug>`'s creative vehicles"

The skill will walk through the 7 phases, pausing at Phase 0 for scope sign-off and after Phase 1 to confirm the competitive set.

## What it doesn't do

- One-off campaign briefs (use a copy/concepting skill instead)
- Sale-period creative
- B2B brand portfolios

This is a **portfolio-level audit tool** tuned to DTC consumer brands with active Meta spend. If you're just trying to write a single ad, this isn't the right tool.

## Cost & time

- **Time**: full v1 run is multi-session. Phase 2 (VoC mining) and Phase 3 (ad pull) are the long ones. Plan for several hours of agent runtime.
- **API cost**: Meta Ad Library MCP calls and visual-analysis calls on the corpus are the main cost drivers. Budget accordingly.

## Source grounding

- **Bob Moesta** (Re-Wired Group) — Jobs-to-be-Done framework, 4 forces of progress, triangulation rule. *Demand-Side Sales 101*.
- **Joanna Wiebe** (Copyhackers) — voice-of-customer mining methodology, foundational questions.
- **Eugene Schwartz** — 5 awareness stages.
- **Meta Ad Library** — public ad data. Does NOT expose impressions or spend; the matrix uses days-active, format saturation, and variant count as proxies.

## License

MIT
