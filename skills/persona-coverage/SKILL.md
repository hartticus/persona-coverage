---
name: persona-coverage
description: Use this skill to build a persona × vehicle coverage matrix for an ecommerce brand and surface gaps in the creative portfolio. Mines voice-of-customer signal to derive Jobs-to-be-Done personas, pulls Meta Ad Library corpora for the brand and its competitive set, classifies creatives by vehicle, and produces a ranked top-10 gap analysis with brief seeds. Triggers on requests to run persona coverage, build a coverage matrix, do a gap analysis on the creative portfolio, find white-space personas, audit creative vehicles, or map where competitors are running creative the brand isn't.
---

# Persona Coverage Matrix

A 7-phase methodology for figuring out which personas a DTC brand is reaching, which vehicles they're reaching them in, and where the gaps are — empirically, from voice-of-customer plus the Meta Ad Library, not from gut.

## When to use

- A brand wants to know if its creative portfolio is concentrated or diversified across personas and formats
- Creative output has plateaued and the team needs to identify net-new angles or vehicles to test
- A new growth advisor / fractional CMO is onboarding a brand and needs a fast structural read of where the creative portfolio actually sits
- Quarterly creative portfolio refresh

Do NOT use for one-off campaign briefs, sale-period creative, or for B2B brands. This is a portfolio-level audit tool tuned to DTC consumer brands with active Meta spend.

## Prerequisites

- **MCP: `ad-library`** — required for Meta Ad Library queries. The skill calls `mcp__ad-library__meta-search-ads` and `mcp__ad-library__analyze-creatives`. If this MCP isn't installed, stop and tell the user to install it before proceeding.
- **Brand context files** — at minimum `brands/<slug>/brand-book.md`. Helpful: `brands/<slug>/products.md`, prior `brands/<slug>/customer-research/voice-of-customer.md`.
- **Time budget** — full v1 run is multi-session. Phase 2 (VoC mining) and Phase 3 (ad pull) are the long ones. Persist state to disk between phases.

## Inputs required

- **Brand slug** (so the skill knows where to write findings)
- **Scope confirmation** before Phase 2 starts — see Phase 0
- **Optional:** seed competitive set (otherwise derived in Phase 1)

## Output location

All artifacts write to `brands/<slug>/persona-coverage/YYYY-MM-DD/` with this structure:

```
00-scope.md
00-method.md                # copy of this skill's protocol, for the run record
01-competitive-set.md
02-voc-raw.md
03-personas.md
03-personas-scored.md
04-ad-corpus/<brand>.json   # one per brand
04-ad-corpus-rollup.md
05-coverage-matrix.md       # main artifact
06-gap-analysis.md          # top 10 gaps with brief seeds
06-vehicle-taxonomy.md
99-summary.md
README.md
```

---

## Phase 0 — Scope (confirm before mining)

Write `00-scope.md` covering:

- **Audience scope** — which sub-portfolios are in/out (e.g., adult vs. kids products). Confirm with user.
- **Market** — US-only is the default. International requires per-country VoC + ad pulls.
- **Time window** — default last 90 days of live + retired ads.
- **SKUs in scope** — which of the brand's own SKUs map to the job being analyzed. Confirm.
- **Per-competitor SKU scope** — for each competitor, only SKUs that target the same job.

Get explicit user sign-off on scope before starting Phase 2. Scope drift mid-run wastes hours.

---

## Phase 1 — Competitive set

Seed a tiered list:

- **Tier 1 — Direct** (same job, same/similar product form)
- **Tier 2 — Adjacent** (different form, overlapping audience)
- **Tier 3 — Job-adjacent** (different form, same persona job)

Ad-pull cap per brand: 200 unique creatives default. Output `01-competitive-set.md` with each brand annotated by `SKUs in scope` and `why included`.

The seed list will be **expanded in Phase 2** via VoC triangulation — any brand mentioned in ≥3 distinct VoC sources gets added.

---

## Phase 2 — VoC mining

**Sources, priority order:**
1. **Reddit** — category-relevant subreddits (e.g., for supplements: `r/Supplements`, `r/GLP1`, `r/Microbiome`, plus brand-name subs)
2. **Amazon 3★/4★ reviews** — top 3 SKUs per direct competitor + the brand itself
3. **YouTube comments** — top 10 review videos in the category

**Volume target:** ≥1,000 verbatim quotes. Continue past saturation — comprehensive coverage beats minimal sufficiency.

**Filtering:**
- Reddit: ≥5 upvotes, US-context preferred, exclude promotional posts
- Amazon: 3★/4★ only (5★ too vague, 1★ situational), verified purchase preferred
- YouTube: ≥5 likes on comment, no single-emoji / spam

**Capture per quote:** source URL, verbatim text, brand mentions, cluster tag placeholder.

**Output:** `02-voc-raw.md` — chronological list with metadata. No clustering yet.

**Done when:** ≥1,000 quotes captured; ≥40% from Reddit; brand-mention list compiled for Phase 1 expansion.

---

## Phase 3 — Ad pull

**For each brand in competitive set + the brand itself:**

- `mcp__ad-library__meta-search-ads` with `country: "US"`, date range last 90 days
- Use `limit: 1000` (the MCP max) with explicit `country` filter. **Do NOT use `fetch_all: true`** — known to paginate incorrectly and stop at ~50% of actual results. Instead: check response tail for cursor; if cursor present, paginate manually with `cursor` param.
- Long-tail / low-impression ads represent real creative variety; don't cap by top-impression.

**Per ad, capture:** primary text (full body), headline, description, creative type, landing URL, first/last seen dates, # platforms, # carousel cards.

**DCO containers** (Format: DCO with N carousel cards): treat each ad as ONE concept candidate based on the primary/first card. Skip per-card explosion to keep API costs bounded — tradeoff documented.

**Visual classification:** run `mcp__ad-library__analyze-creatives` on top creatives per brand to confirm vehicle subtype (UGC F2C vs. brand video vs. founder VSL). Text-only inference is too noisy.

### Dedupe rule (entity-level, LLM-grouped)

Two ads are the SAME concept only if **ALL THREE** match:

- (a) **Body text similarity ≥95%** (full primary text body — NOT just headline. Same headline + different body = different concepts.)
- (b) **Visual description match** — same talent type, same format, same hero shot, same setting, same vibe. For DCO cards, hash at the per-card level.
- (c) **Same landing URL** — different landing URL = different persona target = different concept, even if copy/visual look similar.

**Single- or two-signal matches are NOT grouped.** Headline-alone dedup is too aggressive — collapses persona-distinct creatives into single "concepts" and dramatically understates portfolio surface area (observed under-count: 5–7×).

**Spot-check 20%** before locking dedup results.

**Per unique creative, tag:**
- Vehicle (per Phase 6 taxonomy)
- Apparent persona (per Phase 4 taxonomy, assigned after Phase 4 lands)
- Awareness stage (1 unaware, 2 problem-aware, 3 solution-aware, 4 product-aware, 5 most-aware)
- Days active

**Output:** `04-ad-corpus/<brand>.json` per brand + `04-ad-corpus-rollup.md` with cross-brand counts.

---

## Phase 4 — Personas

Cluster Phase 2 quotes into macro × micro taxonomy using Jobs-to-be-Done framing.

**Each persona includes:**

- **Name** — descriptive (e.g., "Post-Antibiotics Gut Rebuilder," not "Persona A")
- **Parent macro**
- **Triggering job statement** — "I want to ___ so I can ___"
- **Four forces:**
  - **Push** — frustration with status quo
  - **Pull** — what's drawing them to the new solution
  - **Anxiety** — what's holding them back
  - **Habit** — what they'd have to give up
- **≥3 verbatim quotes** from Phase 2, source URLs preserved
- **Triangulation count** — # distinct VoC sources where this cluster appeared

**Triangulation rule:** persona must appear in **≥3 sources** (a "source" = distinct subreddit, Amazon SKU review set, or YouTube video comment thread). Single- or double-sourced clusters get a `single-source` flag and are excluded from gap analysis. Real personas show up in multiple places.

**Output:** `03-personas.md` — unscored taxonomy.

---

## Phase 5 — Persona scoring

Score each persona on three dimensions. **Composite = Reach × Urgency × Brand-fit** (max 125, min 1). Multiplication penalizes weak dimensions correctly — a 5×5×1 = 25 is beaten by a steady 3×3×3 = 27.

### Reach (1–5): % of US adults experiencing this job

| Score | % US adults | Example |
|-------|-------------|---------|
| 1 | <1% | Rare clinical or hyper-niche |
| 2 | 1–5% | Niche behavioral or subcategorical |
| 3 | 5–10% | Substantial subsegment |
| 4 | 10–20% | Mass subsegment |
| 5 | >20% | Mass-market |

**Cite a prevalence source for every Reach score.** For behavioral personas with no direct clinical stat, anchor on nearest clinical adjacent + estimated psychographic prevalence with explicit reasoning chain. No naked guesses.

### Urgency (1–5): how acute the buying decision is

| Score | Trigger character | Example |
|-------|-------------------|---------|
| 1 | Evergreen wellness, no trigger | "general health" |
| 2 | Weak trigger, replaceable | "want more energy" |
| 3 | Recurring trigger, considered | "monthly bloating around cycle" |
| 4 | Strong life-event trigger | "started GLP-1, worried about muscle loss" |
| 5 | Acute medical context, finite window | "post-antibiotic gut rebuild, doctor recommended" |

### Brand-fit (1–5): can the brand credibly serve this persona

Weighted average of three sub-dimensions:

- **Solution credibility (weight 1.0)** — does the brand have a credible ingredient / claim story for this persona's job?
- **Price point fit (weight 1.0)** — does the subscription / unit price match the urgency? Premium expectations need premium signaling; budget personas need entry pricing.
- **Form factor fit (weight 0.5)** — does the product form match the job? Downweighted because perceived solution credibility outweighs form factor when the brand convinces the buyer.

Formula: `(Solution × 1.0 + Price × 1.0 + Form × 0.5) / 2.5`

1 = wrong brand entirely, 5 = native fit.

**Output:** `03-personas-scored.md` — scored taxonomy with citation per score.

---

## Phase 6 — Vehicle taxonomy

Start with the base DTC vocabulary below, enrich with anything novel observed in Phase 3 corpus, drop anything <2 brands run.

### Tier A — include by default (high-volume formats in DTC 2024–2026)

- **Static IMAGE — Packshot/Claim** (single still focused on product or a benefit claim)
- **Static IMAGE — Lifestyle** (single still in lifestyle context)
- **UGC F2C Female** (face-to-camera, female creator, selfie style)
- **UGC F2C Male**
- **Brand Video** (produced, brand-voiced)
- **Stitched UGC Video** (montage of multiple creator clips)
- **Founder VSL** (video sales letter, founder speaking)
- **Native Format Static** (mimics Reddit / SMS / Comments / Article — sub-tag the native type)
- **Structured Testimonial / Before-After Static** (Q&A or B&A layout)
- **DCO Carousel** (Meta dynamic carousel)

### Tier B — vertical-specific, include if observed

- **UGC Expert/Clinical** (white coat, credentials cued)
- **Celebrity Influencer** (known endorser)
- **Quiz Funnel** (CTA leads to quiz, not PDP)
- **Founder Selfie Static** (founder in single still, explainer caption)

### Tier C — deprioritized; drop unless empirically triangulated

- **UGC Desk/Office**
- **Side-by-Side Comparison** (usually sub-treatment of static or UGC, not standalone)

### Sub-tagging Native Format Static

When a static ad mimics a native format, sub-tag:
- `native:reddit` — Reddit screenshot mimic
- `native:sms` — SMS conversation mimic
- `native:comments` — IG/FB comment thread mimic
- `native:article` — editorial article / listicle mimic

### Inclusion rule

A vehicle is **INCLUDED** in the final taxonomy if **≥2 brands** in the competitive set run it. Single-brand vehicles are dropped UNLESS they represent a known DTC category that's strategically meaningful — kept with footnote.

**Output:** `06-vehicle-taxonomy.md` — final column list with definitions and 1–2 corpus examples per vehicle.

---

## Phase 7 — Classify, build matrix, find gaps

**Cell content:** count of the brand's unique creatives in (persona, vehicle) cell.

**Multi-persona ads:** assign by **primary pull** (strongest force in copy). Flag as multi-persona in per-ad metadata for later inspection.

### Cell flag algorithm

| Brand count | Competitor coverage | VoC strength | Flag |
|-------------|---------------------|--------------|------|
| ≥10 | any | any | **Covered (heavy)** |
| 3–9 | any | any | **Covered (moderate)** |
| 1–2 | any | any | **Light test** |
| 0 | ≥2 brands | any | **Gap fill recommended** |
| 0 | 1 brand | persona score ≥27 | **Net-new opportunity** |
| 0 | 0 brands | persona score ≥27 AND triangulated (≥3 VoC sources) | **Triangulated gap** |
| 0 | 0 brands | persona score <27 | **Empty (deprioritized)** |

Alternative: use brand-relative deciles instead of absolute thresholds when the competitive set has wildly different ad volumes. Confirm with user before classifying.

### Top-line metrics computed

- Total ads analyzed (unique creatives, brand + competitive set)
- Distinct concept count (brand only, post-dedupe)
- UGC creator testimonial count
- Founder VSL count
- Awareness-stage distribution (% per stage)
- Male UGC presenter count (or whichever demographic split is strategically relevant)

### Outputs

- `05-coverage-matrix.md` — matrix + top-line stats (the main artifact)
- `06-gap-analysis.md` — top 10 gaps ranked by `persona composite × competitor triangulation strength`, each with a 2-sentence brief seed

---

## Cross-cutting rules

- **Caching:** raw ad pulls cached in `04-ad-corpus/`. Re-runs read cache, don't re-pull, unless explicit refresh.
- **Spot-check:** at every classification step (dedup, vehicle tag, persona tag), sample 20% and human-review before locking.
- **Source citations:** every persona, every score, every flag carries a URL or file pointer. No dangling claims.
- **Iteration order:** Phases 2 + 3 interleave. VoC mining surfaces brand mentions → add to set → pull their ads → mentions stabilize. Don't lock the competitive set before Phase 2 is complete.
- **State persistence:** all intermediate state on disk between phases. No "hold it in memory" — token budgets break the build otherwise.

---

## Anti-patterns

- **Headline-only dedup.** Collapses persona-distinct creatives. Always use body + visual + landing URL.
- **Top-impression-only ad pulls.** Long tail is where creative variety lives. Pull everything.
- **Demographic personas** ("28-year-old marketing professional"). JTBD is context, not person.
- **Synthesizing personas from <50 quotes.** Projection, not extraction.
- **Locking the competitive set before VoC mining.** You miss the brands customers actually compare to.
- **Inferring vehicle from text alone.** Run visual analysis on top creatives. UGC subtype matters.
- **Reporting cell counts as ground truth without spot-checking.** 20% sample, every time.

---

## Source grounding

- **Bob Moesta** (Re-Wired Group) — Jobs-to-be-Done framework, 4 forces of progress (push/pull/anxiety/habit), triangulation rule. *Demand-Side Sales 101*.
- **Joanna Wiebe** (Copyhackers) — voice-of-customer mining methodology, foundational questions.
- **Eugene Schwartz** — 5 awareness stages (unaware → problem-aware → solution-aware → product-aware → most-aware).
- **Meta Ad Library** — public ad data, US filter. Note: does NOT expose impressions or spend. All "performance" signals derive from days-active, format saturation, and variant count.
