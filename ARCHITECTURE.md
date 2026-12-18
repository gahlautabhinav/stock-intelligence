# Stock Intelligence PA — Architecture Reference

> Deep technical reference. For setup and usage, see README.md.
> Last updated: 2026-07-03

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Component Map](#2-component-map)
3. [Full Data Flow](#3-full-data-flow)
4. [Cloud Agents](#4-cloud-agents)
5. [Relay (Cloudflare Worker)](#5-relay-cloudflare-worker)
6. [Data Layer](#6-data-layer)
7. [GitHub Pages Dashboard](#7-github-pages-dashboard)
8. [Telegram Delivery](#8-telegram-delivery)
9. [JSON Schema Reference](#9-json-schema-reference)
10. [Repository Structure](#10-repository-structure)
11. [Key Design Decisions](#11-key-design-decisions)
12. [Hard Constraints](#12-hard-constraints)
13. [Known Failure Modes & Mitigations](#13-known-failure-modes--mitigations)
14. [Cost Breakdown](#14-cost-breakdown)
15. [Operations Guide](#15-operations-guide)
16. [Sequence Diagrams](#16-sequence-diagrams)
17. [Strategy Review Loop (Self-Improvement)](#17-strategy-review-loop-self-improvement)

---

## 1. System Overview

Stock Intelligence PA is a fully automated, zero-infrastructure pre-market intelligence system for NSE (India) trading. It runs entirely on cloud services at no cost.

**Problem it solves:** Intraday opportunities on NSE are macro-correlated (e.g., a crude oil overnight drop makes airline stocks bullish at open). By the time a trader reads the news manually, the move has already happened. This system delivers a structured, actionable brief at 8:00 AM IST — before NSE opens at 9:15 AM — and reconciles picks against actual market close data at 3:45 PM IST.

**What it does not do:** This is a personal intelligence assistant, not a trading execution system. It produces analysis and picks for human review. Nothing touches a brokerage API.

### System Goals

| Goal | How it is achieved |
|------|--------------------|
| Deliver brief before NSE open | Morning agent scheduled 8:00 AM IST via claude.ai routine |
| Zero manual intervention | Fully automated via Anthropic cloud routines (Mon–Fri) |
| Accurate pick tracking | Evening agent fetches actual NSE close prices and updates JSON |
| Accessible anywhere | GitHub Pages dashboard — no login, no app to install |
| No recurring cost | All components on free tiers |

---

## 2. Component Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                      EXTERNAL DATA SOURCES                          │
│                                                                     │
│  Yahoo Finance (REST)    ET Markets (RSS)    Web Search (Brave/Bing)│
│  finance.yahoo.com       economictimes.com    (FII/DII flows, macro) │
└────────────┬─────────────────────────┬───────────────┬─────────────┘
             │                         │               │
             ▼                         ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    ANTHROPIC CLOUD (claude.ai/code)                 │
│                                                                     │
│  ┌──────────────────────────────┐  ┌──────────────────────────────┐ │
│  │     MORNING AGENT            │  │     EVENING AGENT            │ │
│  │  Routine: trig_014yZyW2H8   │  │  Routine: trig_01FXHWTMHq   │ │
│  │  Schedule: 8:00 AM IST      │  │  Schedule: 3:45 PM IST       │ │
│  │  Mon–Fri only               │  │  Mon–Fri only                │ │
│  │                              │  │                              │ │
│  │  1. Fetch Yahoo Finance      │  │  1. Read today's entry       │ │
│  │  2. Parse ET RSS             │  │     via raw.githubusercontent │ │
│  │  3. WebSearch FII/macro      │  │  2. Fetch .NS close prices   │ │
│  │  4. Analyze correlations     │  │     (3-source fallback)      │ │
│  │  5. Generate JSON entry      │  │  3. Update picks with        │ │
│  │  6. POST → Worker (relay)    │  │     actual_open/close/pct    │ │
│  │  7. Send 2 Telegram msgs     │  │  4. POST → Worker (relay)    │ │
│  └──────────────┬───────────────┘  │  5. Send EOD Telegram recap  │ │
│                 │                  └───────────────┬──────────────┘ │
└─────────────────│──────────────────────────────────│────────────────┘
                  │                                  │
                  │  HTTPS POST (JSON)               │  HTTPS POST (JSON)
                  ▼                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   CLOUDFLARE WORKER (relay)                         │
│            URL: <RELAY_WEBHOOK_URL>                     │
│            Name: "stock-intel-relay" — source: cloudflare-worker/   │
│                                                                     │
│  Receives: { "action": "morning"|"eod"|"test", "entry": {...} }    │
│            header: X-Relay-Secret (rejects anything else, 403)     │
│                                                                     │
│  morning → Create data/YYYY-MM-DD.json                              │
│           → Update data/index.json (append + sort)                  │
│  eod     → Overwrite data/YYYY-MM-DD.json (with actuals)           │
│  test    → Read-only token probe, writes nothing                    │
│                                                                     │
│  Uses: GitHub API (api.github.com) — no proxy on this edge          │
│  Secrets: GITHUB_PAT + RELAY_SECRET, set via `wrangler secret`,      │
│           never in source — source itself is tracked in git         │
└─────────────────────────┬───────────────────────────────────────────┘
                          │
                          │  GitHub REST API (PAT auth)
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│              GITHUB REPO: gahlautabhinav/stock-intelligence         │
│                                                                     │
│  data/                                                              │
│  ├── index.json          ← sorted array of all trading dates        │
│  ├── 2026-06-16.json                                                │
│  ├── 2026-06-17.json                                                │
│  └── ...                                                            │
│                                                                     │
│  docs/                   ← served by GitHub Pages                   │
│  ├── index.html                                                     │
│  ├── style.css                                                      │
│  └── app.js                                                         │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────────┐   ┌─────────────────┐
│   TELEGRAM   │    │   GITHUB PAGES   │   │  raw.github     │
│              │    │  (docs/ folder)  │   │  (CDN reads)    │
│  Morning     │    │                  │   │                 │
│  brief (×2)  │    │  dashboard SPA   │   │  Agent reads    │
│              │    │  auto-refreshes  │   │  today's entry  │
│  EOD recap   │    │  every 5 min     │   │  (no auth)      │
│  (×1)        │    │                  │   │                 │
└──────────────┘    └──────────────────┘   └─────────────────┘
                           ▲
                    Browser fetches
                    raw.githubusercontent.com
                    (same CDN, no GitHub API)
```

---

## 3. Full Data Flow

### Morning Flow (8:00 AM IST)

```
Yahoo Finance (v8 JSON API)
├── GIFT Nifty futures (%5ENSEI proxy)
├── S&P 500 (^GSPC)
├── Crude Oil (CL=F)
├── USD/INR (INR=X)
└── Gold (GC=F)
              │
              ├──── ET Markets RSS feed (economictimes.com)
              │     └── Top India business headlines
              │
              ├──── WebSearch
              │     ├── FII/DII net flows (previous session)
              │     └── Macro events (Fed, RBI, global cues)
              │
              ▼
    Morning Agent (Claude claude-sonnet-4-6 on Anthropic Cloud)
              │
              │   Sector correlation analysis:
              │   - Crude ↓ → Airlines, Paints, Logistics BULLISH
              │   - USD/INR ↑ → IT exporters BULLISH, importers BEARISH
              │   - FII buying → broad market BULLISH
              │   - Gold ↑ → risk-off signal → CAUTIOUS
              │
              ▼
    Structured JSON entry generated
              │
       ┌──────┴──────────────┐
       │                     │
       ▼                     ▼
  Telegram API         Cloudflare Worker
  (2 messages)         POST {"action":"morning","entry":{...}}
  - Morning brief      header: X-Relay-Secret
  - Top picks detail         │
                             ▼
                    ┌────────┴────────┐
                    │                 │
                    ▼                 ▼
             GitHub API         GitHub API
             PUT data/          PUT data/
             2026-07-03.json    index.json
             (create new)       (append date, sort)
                    │
                    ▼
             GitHub Pages CDN propagates within ~30s
```

### Evening Flow (3:45 PM IST)

```
raw.githubusercontent.com
└── data/2026-07-03.json   ← today's morning entry (no auth, no proxy)
              │
              ▼
    Evening Agent reads picks[] from entry
              │
              ▼
    For each pick symbol (e.g., INDIGO.NS):
    ├── Try Yahoo Finance v8 API  (primary)
    ├── Try Yahoo Finance v7 API  (fallback 1)
    └── Try WebSearch "INDIGO NSE close price today"  (fallback 2)
              │
              ▼
    Enriched JSON:
    picks[i].actual_open         = NSE opening price
    picks[i].actual_close        = NSE closing price
    picks[i].actual_pct_change   = (close - open) / open × 100
    picks[i].hit_target          = actual_pct_change >= target_pct
    entry.eod_updated            = true
    entry.eod_summary            = "INDIGO +1.73% ✅  BAJFINANCE -0.4% ❌"
              │
       ┌──────┴──────────────┐
       │                     │
       ▼                     ▼
  Telegram API         Cloudflare Worker
  (1 EOD message)      POST {"action":"eod","entry":{...}}
  - Accuracy stats      header: X-Relay-Secret
  - Per-pick result          │
                             ▼
                       GitHub API
                       PUT data/2026-07-03.json
                       (overwrite with actuals)
```

### Dashboard Read Flow (browser, any time)

```
Browser loads https://gahlautabhinav.github.io/stock-intelligence
              │
              ▼
  docs/index.html → loads docs/style.css + docs/app.js
              │
              ▼
  app.js: fetch https://raw.githubusercontent.com/.../data/index.json
              │
              ▼
  Parse: ["2026-06-16", "2026-06-17", ..., "2026-07-03"]
              │
              ▼
  Promise.all() → parallel fetch all per-day files
  raw.githubusercontent.com/.../data/2026-06-16.json
  raw.githubusercontent.com/.../data/2026-06-17.json
  ...
              │
              ▼
  Sort descending by date → render UI
  Auto-repeat every 5 minutes (setInterval)
```

---

## 4. Cloud Agents

Both agents run on **claude.ai/code routines** — Anthropic's scheduled cloud execution environment. They have no persistent state between runs. Each run is a fresh Claude session executing a structured prompt.

### 4.1 Morning Agent

| Attribute | Value |
|-----------|-------|
| Routine ID | `trig_014yZyW2H8Mpq2GQeMsG5SDy` |
| Schedule | 8:00 AM IST, Monday–Friday |
| Model | claude-sonnet-4-6 |
| Cloud Environment ID | `env_01F43Fu7teMY2kT4rS1cdDWn` |
| Prompt file (local) | `agents/morning-agent-prompt.md` |

**Execution steps inside the prompt:**

0. **Holiday check** (added 2026-10-21, §13 F8) — today's IST date against a hardcoded 2026
   NSE holiday table. On a match: one short Telegram message, stop — nothing past this point runs.
1. **Fetch global snapshot** — Yahoo Finance JSON API for GIFT Nifty, S&P 500, Crude Oil, USD/INR, Gold, India VIX
2. **Fetch India news** — ET Markets RSS (economictimes.com) parsed via `urllib` in an inline Python heredoc
3. **WebSearch** — FII/DII net flows from previous session, key macro events overnight
4. **Sector correlation analysis** — Claude reasons over the data: crude change → energy/airline/paints impact; FII flow direction → broad market tone; USD/INR move → IT/pharma vs import-heavy sectors
4.5. **Read strategy weights** (added 2026-10-08, §17.8) — `data/strategy/rule_weights.json` via raw.githubusercontent, fails open to no bias if absent/unreadable
5. **JSON construction** — Output formatted as the per-day schema (see Section 9)
6. **Write to GitHub** — Two-part block: Part A writes JSON to `/tmp/today_entry.json`; Part B reads it and POSTs to the Cloudflare Worker relay via `urllib.request`, trusting its receipt as ground truth (see §5.3, §13 F7)
7. **Telegram** — Two messages sent inline: (1) market mood + snapshot + FII (2) sector outlook + top picks

**Why two Telegram messages:** Telegram has a 4096-character limit per message. The full brief exceeds this. Message 1 covers the macro picture; Message 2 covers picks and sector calls.

### 4.2 Evening Agent

| Attribute | Value |
|-----------|-------|
| Routine ID | `trig_01FXHWTMHqss4oNU6b9KGJ1D` |
| Schedule | 3:45 PM IST, Monday–Friday |
| Model | claude-sonnet-4-6 |
| Prompt file (local) | `agents/evening-agent-prompt.md` |

**Execution steps inside the prompt:**

0. **Holiday check** (added 2026-10-21, §13 F8) — same table as the morning agent's Step 0,
   checked *before* Step 1 so a holiday never even reaches the missing-file logic below.
1. **Read morning entry** — Fetches `https://raw.githubusercontent.com/gahlautabhinav/stock-intelligence/main/data/YYYY-MM-DD.json` (today's date computed inline). This path is not blocked by Anthropic's proxy. Missing on an unlisted (non-holiday) date → Step 1B alert, not silence (§13 F3).
2. **Fetch NSE closing prices** — For each pick symbol, tries three sources in order:
   - Yahoo Finance v8 API (`query1.finance.yahoo.com/v8/finance/chart/SYMBOL.NS`)
   - Yahoo Finance v7 API (`query1.finance.yahoo.com/v7/finance/quote?symbols=SYMBOL.NS`)
   - WebSearch fallback (`"SYMBOL NSE close price today"`)
   - **Total failure** (every symbol *and* Nifty 50, not just one stock) → Step 2B: skip the
     write entirely, alert, stay recoverable (added 2026-10-23, §13 F2)
3. **Compute actuals** — Calculates `actual_pct_change`, `hit_target`, and `direction_correct`
   booleans (the latter added 2026-10-08, §9, §17.3)
4. **Write updated entry** — Two-part block, same pattern as morning
5. **Send EOD Telegram** — Single message with accuracy summary

### 4.3 Two-Part Agent Block Pattern

Both agents use a specific prompt engineering pattern to prevent a known bug:

```
# Part A — agent pastes actual JSON values here
cat > /tmp/today_entry.json << 'JSONEOF'
{
  "date": "2026-07-03",
  ...actual computed values...
}
JSONEOF

# Part B — fixed code, never modified by agent
python3 - << 'PYEOF'
import json, urllib.request, urllib.parse
with open('/tmp/today_entry.json') as f:
    entry = json.load(f)

payload = json.dumps({"action": "morning", "entry": entry}).encode()
req = urllib.request.Request(
    "<RELAY_WEBHOOK_URL>",
    data=payload,
    headers={"Content-Type": "application/json"},
    method="POST"
)
resp = urllib.request.urlopen(req, timeout=30)
print(resp.read().decode()[:300])
PYEOF
```

**Why this pattern exists:** In an earlier design, the prompt asked the agent to fill a Python variable: `entry = PASTE_ACTUAL_ENTRY_DICT_HERE`. The agent would sometimes replace this with a Python variable name (e.g., `entry = today_data`) instead of the actual dict literal, causing a `NameError` at runtime. The agent would then report "GitHub write failed — proxy blocked" masking the real error. The two-part pattern forces the agent to produce valid JSON in Part A, which Part B reads from disk — the Python code in Part B is never modified by the agent.

---

## 5. Relay (Cloudflare Worker)

> **History:** this relay ran on Pipedream from launch until 2026-09-14, then migrated to a
> Cloudflare Worker. Two reasons: Pipedream's free-tier invocation credits were running down
> toward half-used from normal operation plus debugging traffic, and Pipedream's HTTP trigger
> has a response-mode setting that silently defaults to a canned `200 {"success":true}` unless
> explicitly switched — the exact defect that let F7 (§13) run undetected for 37 days, and that
> caused a second false alarm on 2026-09-07 even after the switch was supposedly made. A
> Cloudflare Worker has no such setting: returning a `Response` object *is* the response, so
> that whole failure class cannot exist. The Pipedream workflow was deleted on 2026-09-26 once
> the Worker had proven itself in production. Decision record: §11 Decision 2.

### 5.1 Why a Relay Exists at All

Anthropic's cloud agent execution environment routes all outbound HTTP through a proxy. This proxy **blocks all write operations to `api.github.com`** with HTTP 403:

```
403 Forbidden
"Write access to this GitHub API path is not permitted through this proxy"
```

This applies to: PUT, POST, PATCH, DELETE on `api.github.com`. It does **not** block:
- `raw.githubusercontent.com` (CDN reads — used for reading data files)
- `api.telegram.org` (if added to the network egress allowlist)
- All other non-GitHub-API endpoints, including a Cloudflare Worker's own `*.workers.dev` domain

The relay is an untethered proxy of its own: the agent POSTs JSON to the Worker's URL, and the
Worker writes to the GitHub API using a PAT it holds, outside Anthropic's proxy entirely.

*This block has not been retested since the system was first built. If it has since been
lifted, the agents could write to `api.github.com` directly and the relay could be deleted —
see §11 Decision 2 for the retest instructions.*

### 5.2 Relay Specification

| Attribute | Value |
|-----------|-------|
| URL | `<RELAY_WEBHOOK_URL>` — **not published here.** The endpoint accepts writes to the repo, so treat it as a credential even though it also requires a secret header. Live value lives in the two agent prompts (gitignored). |
| Method | POST |
| Content-Type | `application/json` |
| Auth | Header `X-Relay-Secret: <value>` — request is rejected with `403 {"ok":false,"error":"forbidden"}` if missing or wrong. The Worker compares against its own `RELAY_SECRET` secret. |
| Worker name | `stock-intel-relay` |
| Source | `cloudflare-worker/src/index.js` — **tracked in git**, unlike the old Pipedream workflow which lived only in a web UI. No secrets in source; both `GITHUB_PAT` and `RELAY_SECRET` are set via `wrangler secret put` and encrypted at rest. |

**Request payload:**

```json
// Morning write
{
  "action": "morning",
  "entry": { ...full per-day schema... }
}

// Evening update
{
  "action": "eod",
  "entry": { ...per-day schema with actuals added... }
}

// Token probe (writes nothing — used by the rotation runbook, §15.6)
{
  "action": "test"
}
```

**Response shape** — every path returns explicit JSON, there is no silent default:

| Case | HTTP | Body |
|---|---|---|
| success | 200 | `{"ok":true,"action":...,"date":...,"day":"<commit sha>",...,"token_days_left":N}` |
| bad/missing secret | 403 | `{"ok":false,"error":"forbidden"}` |
| bad payload | 400 | `{"ok":false,"error":"bad payload: ..."}` |
| GitHub rejected the write | 502 | `{"ok":false,"error":"PUT ... -> <status>: <GitHub's own message>"}` |
| eod with no morning file | 404 | `{"ok":false,"error":"no morning file for <date> - cannot apply EOD update"}` |

The `day` field on a successful morning/eod response is the commit sha GitHub returned for that
PUT — proof positive the write landed, not a guess. The agents trust this value directly rather
than re-reading the file afterward; see §13 F7 for why a separate read-back was tried and
removed.

### 5.3 Relay Logic

```
Receive HTTP POST
    │
    ├── missing/wrong X-Relay-Secret header → 403, stop (no GitHub call made)
    │
    ├── action === "test"     ← write-free token probe, used by the rotation runbook
    │     └── GitHub API: GET /repos/... → returns repo_status + token_days_left
    │
    ├── action === "morning"
    │     ├── GitHub API: GET  contents/data/YYYY-MM-DD.json  (sha if a rerun; 404 → null)
    │     ├── GitHub API: PUT  contents/data/YYYY-MM-DD.json  (base64, branch: main)
    │     ├── GitHub API: GET  contents/data/index.json       (content AND sha in one call)
    │     └── GitHub API: PUT  contents/data/index.json       (append, dedupe, sort — only if new)
    │
    └── action === "eod"
          ├── GitHub API: GET  contents/data/YYYY-MM-DD.json  (404 → respond 404, no morning brief)
          └── GitHub API: PUT  contents/data/YYYY-MM-DD.json  (overwrite with actuals)

Every GitHub call checks status. Any non-2xx -> Response.json({ok:false, error}, {status:502}).
Success -> Response.json({ok:true, ..., token_days_left}, {status:200}).
```

**One configuration requirement, enforced by the code itself, not a UI toggle:** the PAT lives
in the Worker secret `GITHUB_PAT`, set via `npx wrangler secret put GITHUB_PAT` from
`cloudflare-worker/` — never in the source file and never in an agent prompt. Fine-grained,
scoped to this repo only, **Contents: Read and write**, 30-day expiry (see §15.6). If the
secret is unset, every request fails fast with an explicit `500 {"ok":false,"error":"GITHUB_PAT
secret not set on the Worker"}` rather than silently defaulting to anything.

**Why index.json is read through the authenticated Contents API rather than
`raw.githubusercontent.com`:** raw is CDN-cached ~5 minutes, so a retry could read a stale index
and re-append a date that was already written — this produced the duplicate `index: add
2026-07-03` commits visible in git history (from the Pipedream era). The authenticated read is
never cached and returns the content and the sha in a single call, so it is both correct and
one request cheaper.

### 5.4 Why Not a GitHub Action

GitHub Actions could in theory do this (triggered by repository_dispatch). However:
- It would require the agent to make an API call to `api.github.com/repos/.../dispatches` — which is also blocked by Anthropic's proxy
- There is no way for the cloud agent to trigger a GitHub Action without going through the blocked API

The relay's free tier comfortably covers 2 invocations per weekday (40/month), with ample headroom for manual reruns — see §14 for the current Cloudflare Workers numbers (100,000 requests/day).

---

## 6. Data Layer

The data layer is the GitHub repository's `data/` folder, served as static JSON files via `raw.githubusercontent.com`.

### 6.1 Architecture: Per-Day Files

```
data/
├── index.json          ← directory of all dates
├── 2026-06-16.json     ← one file per trading day
├── 2026-06-17.json
├── 2026-06-18.json
├── 2026-06-19.json
├── 2026-06-20.json
├── 2026-06-23.json
└── 2026-07-03.json
```

**index.json structure:**

```json
["2026-06-16","2026-06-17","2026-06-18","2026-06-19","2026-06-20","2026-06-23","2026-07-03"]
```

Sorted ascending (oldest first). Dashboard sorts descending for display.

### 6.2 Design: Why Per-Day Files

Three alternatives were considered:

| Approach | Problem |
|----------|---------|
| Single `briefings.json` (append-only array) | Evening agent must read the full array, find today's entry by date, modify it, and write the entire array back. Risk of race condition if file is large. GitHub API requires reading the file first (to get its SHA), then writing — doubling API calls. |
| Database (Supabase, Firebase, etc.) | Introduces a paid service dependency and requires the agent to authenticate to yet another API. |
| Per-day files + index.json | Evening agent only needs to overwrite one small file (today's). No array parsing. No merge conflicts possible. Index grows by one line per trading day. |

The per-day approach trades a slightly more complex dashboard fetch (parallel requests) for a much simpler write path in both agents.

### 6.3 Update Lifecycle

```
Day start (8:00 AM IST):
  data/2026-07-03.json  ← CREATED by morning agent
  data/index.json       ← "2026-07-03" APPENDED

Day end (3:45 PM IST):
  data/2026-07-03.json  ← OVERWRITTEN by evening agent
                           (same structure, picks now have actual_* fields)
  data/index.json       ← unchanged (date already in index)
```

### 6.4 Access Patterns

| Consumer | Endpoint | Auth | Frequency |
|----------|----------|------|-----------|
| Evening agent (read) | `raw.githubusercontent.com/...data/YYYY-MM-DD.json` | None (public repo) | Once per day |
| Dashboard (read index) | `raw.githubusercontent.com/...data/index.json` | None | Every 5 min |
| Dashboard (read day files) | `raw.githubusercontent.com/...data/YYYY-MM-DD.json` | None | Every 5 min (all files in parallel) |
| Cloudflare Worker (write) | `api.github.com/repos/.../contents/data/...` | PAT | Twice per day |

All reads go through `raw.githubusercontent.com` — GitHub's CDN for raw file content. No API authentication needed. Responses are cached at the CDN edge; the dashboard adds a cache-busting `?t=Date.now()` query parameter to each request to ensure freshness.

---

## 7. GitHub Pages Dashboard

### 7.1 Deployment

Deployed via GitHub Actions on every push to `main`. The workflow (`.github/workflows/pages.yml`) uploads the `docs/` folder as a Pages artifact and deploys it. No build step — pure static HTML/CSS/JS.

```
Push to main
    │
    ▼
GitHub Action: Deploy GitHub Pages
    ├── actions/checkout@v4
    ├── actions/configure-pages@v5
    ├── actions/upload-pages-artifact@v3 (path: ./docs)
    └── actions/deploy-pages@v4
```

Live URL: `https://gahlautabhinav.github.io/stock-intelligence`

### 7.2 Application Architecture

Single-page application in vanilla JavaScript. No framework, no bundler, no build step.

```
index.html
├── Imports: style.css, app.js
└── Imports: LightweightCharts v4 (CDN, unpkg.com)

app.js — ~700 lines, organized as:
├── Config (BASE_RAW URL, REFRESH_MS = 5min)
├── State (briefings[], _charts{})
├── Init (DOMContentLoaded → loadData + setInterval)
├── Theme (localStorage, data-theme attribute on <html>)
├── Data (loadData → fetch index → parallel fetch days)
├── Tabs (Today / History / Performance)
├── Renderers
│   ├── renderToday()
│   ├── renderHistory() + renderHistoryRow()
│   ├── renderStats()
│   ├── renderMoodBanner()
│   ├── renderFIIBanner()
│   ├── renderSnapshot()
│   ├── renderNewsList()
│   ├── renderSectors()
│   ├── renderPicks()
│   └── renderRisks()
├── Charts (LightweightCharts)
│   ├── renderCharts() — entry point (lazy: only fires when Performance tab active)
│   ├── renderAccuracyHistoryChart() — reads loadAccuracyHistory()'s accuracyHistory state
│   │   (data/strategy/accuracy_history.json); 50% coin-flip reference line forced into the
│   │   visible range via autoscaleInfoProvider set at series-creation time (applyOptions()
│   │   after the fact does not take effect for this option)
│   ├── renderSnapshotChart() — line chart per macro metric; FII renders as a zero-centered
│   │   histogram instead (signed flow, not a price level) via METRICS.fii.isFlow
│   ├── makeChart() — factory with theme-aware config
│   ├── renderSectorHeatmap() — CSS table grid (not LightweightCharts); reads
│   │   loadSectorWeights()'s sectorWeights state, buckets via the dashboard's own
│   │   SYMBOL_SECTOR copy (weightCell/trackCell), and groups rows via
│   │   normalizeSector()/SECTOR_ALIAS_RULES (see §17.4)
│   └── renderSectorCorrelation() — pairwise sector agreement on BULLISH/BEARISH outlook
│       days, via computeSectorCorrelations(); flags sector pairs that are "the same bet
│       twice" vs genuine hedge pairs, MIN_PAIR_N=6
└── Helpers (todayStr, fmtDate, fmtTime, calcAccuracy, updateMarketStatus)
```

### 7.3 Data Fetching

```javascript
// Cache-busted parallel fetch of all day files
const t = Date.now();
const idxRes = await fetch(INDEX_URL + '?t=' + t);
const dates  = await idxRes.json();
const dayFiles = await Promise.all(
  dates.map(date =>
    fetch(`${BASE_RAW}/data/${date}.json?t=${t}`)
      .then(r => r.ok ? r.json() : null)
      .catch(() => null)   // bad file → null, filtered out
  )
);
briefings = dayFiles.filter(Boolean);
```

**Fallback:** If the index-based fetch fails entirely, `loadData` falls back to the legacy `data/briefings.json` (the old monolithic array, preserved for backward compatibility).

### 7.4 Performance Tab and Chart Rendering

LightweightCharts uses `autoSize: true` to fill its container. When the Performance tab is hidden (display: none), the container measures 0×0 pixels, resulting in invisible charts. To avoid this:

- `renderCharts()` is called only when the Performance tab is clicked (tab `click` handler) and on initial load only if that tab is already active
- `makeChart()` destroys any existing chart instance before creating a new one to avoid DOM leaks on theme switches

### 7.5 Tabs

| Tab | Content | Data source |
|-----|---------|-------------|
| Today | Today's full brief (mood, FII, snapshot, news, sectors, picks, EOD results if available) | `briefings.find(x => x.date === todayStr()) \|\| briefings[0]` |
| History | Collapsible rows for all past days, sorted descending | All `briefings[]`, mapped to expandable rows |
| Performance | Weekly backtest accuracy trend (vs 50% baseline), aggregate stats (win rate, avg move), per-stock table, macro trend charts (incl. FII net flow), sector outlook tracker (last 10 trading days + full-history Weight/Track Record per sector), sector correlation (move-together / hedge pairs) | Computed from all `briefings[]`; Weight from `data/strategy/rule_weights.json`; accuracy trend from `data/strategy/accuracy_history.json` |

### 7.6 Market Status Indicator

Computed client-side from browser clock converted to IST:

```
09:15–15:30 IST, Mon–Fri   → "Open"       (green)
08:00–09:15 IST, Mon–Fri   → "Pre-Market" (amber)
All other times             → "Closed"     (gray)
Sat–Sun                    → "Closed"
```

---

## 8. Telegram Delivery

### 8.1 Bot Configuration

| Attribute | Value |
|-----------|-------|
| Bot token | Stored in `agents/morning-agent-prompt.md` (git-ignored) |
| Chat ID | Stored in agent prompts (git-ignored) |
| API endpoint | `https://api.telegram.org/bot{TOKEN}/sendMessage` |

**Critical:** Telegram's API (`api.telegram.org`) is blocked by Anthropic's cloud egress by default. It must be explicitly added to the network allowlist in **claude.ai/code → Settings → Environment → Network**. This is a one-time setup per cloud environment. If the environment ID changes, this must be reconfigured.

### 8.2 Send Pattern

All Telegram messages use this exact pattern — no deviations:

```python
python3 - << 'PYEOF'
import urllib.request, urllib.parse
TOKEN   = "..."
CHAT_ID = "..."
URL     = "https://api.telegram.org/bot" + TOKEN + "/sendMessage"
msg = """YOUR MESSAGE TEXT HERE"""
data = urllib.parse.urlencode({"chat_id": CHAT_ID, "text": msg}).encode("utf-8")
req  = urllib.request.Request(URL, data=data, method="POST")
try:
    resp = urllib.request.urlopen(req, timeout=20)
    print("RESULT:", resp.read().decode()[:200])
except Exception as e:
    print("ERROR:", str(e))
PYEOF
```

**No `parse_mode`.** The `parse_mode=HTML` parameter was removed after the ampersand in "S&P 500" triggered Telegram's HTML parser and returned HTTP 400. Plain text mode has no such edge cases.

**No `requests` library.** Cloud agents may not have `requests` installed. `urllib` is Python stdlib — always available.

**No temp files for Telegram.** Messages are short enough to embed inline. Temp files are only used for the JSON payload sent to the relay (to prevent the agent from treating Python variable names as literal values).

### 8.3 Message Structure

**Morning message 1** (sent ~8:00 AM IST):
```
STOCK INTELLIGENCE PA — [Date] [Day]
Market Mood: BULLISH/BEARISH/CAUTIOUS/NEUTRAL

MARKET SNAPSHOT:
GIFT Nifty: 24,280 (+0.74%)
S&P 500: 5,890 (+0.31%)
Crude Oil: $78.5/bbl (-1.20%)
USD/INR: ₹83.40 (+0.05%)
Gold: $2,340/oz (+0.20%)

FII/DII: Net Buyers ₹450 Cr (prev session)

KEY MACRO EVENTS:
• [Event 1]
• [Event 2]
```

**Morning message 2** (sent immediately after):
```
SECTOR OUTLOOK:
• Airlines: BULLISH — Crude -1.2%
• IT: BULLISH — Weak INR
• FMCG: NEUTRAL

TOP PICKS:
1. INDIGO.NS
   Catalyst: Crude oil -1.2% overnight
   Watch zone: ₹4,850–4,920 | Target: +2.5% | SL: ₹4,800
   Logic: ...

RISKS: RBI surprise, Global risk-off
```

**Evening message** (sent ~3:45 PM IST):
```
EOD RECAP — [Date]
Picks Result: 2/3 correct (67%)

✅ INDIGO: +1.73% (Target was +2.5% — near miss, still directionally correct)
❌ BAJFINANCE: -0.4% (Target +1.8%)
✅ TITAN: +2.1% (Target +1.5% — exceeded)

Avg actual move: +1.1%
```

---

## 9. JSON Schema Reference

### Per-Day File (`data/YYYY-MM-DD.json`)

```json
{
  "date": "2026-07-03",
  "day": "Thursday",

  "snapshot": {
    "gift_nifty": { "value": 24280,  "change_pct": 0.74  },
    "sp500":      { "value": 5890,   "change_pct": 0.31  },
    "crude_oil":  { "value": 78.5,   "change_pct": -1.20 },
    "usd_inr":    { "value": 83.40,  "change_pct": 0.05  },
    "gold":       { "value": 2340,   "change_pct": 0.20  },
    "india_vix":  { "value": 14.2,   "change_pct": -1.1, "regime": "NORMAL" }
  },

  "fii": {
    "net_cr": 450,
    "direction": "buying"
  },

  "news": [
    {
      "headline": "Crude oil falls 1.2% on demand fears",
      "what_happened": "WTI crude dropped overnight after IEA revised demand estimates downward.",
      "why_it_matters": "Lower crude reduces input costs for airlines, paints, and logistics.",
      "affected_stocks": ["INDIGO", "INTERGLOBE", "ASIANPAINT"],
      "sentiment": "bullish"
    }
  ],

  "sector_outlook": [
    { "sector": "Airlines",    "outlook": "BULLISH",  "reason": "Crude -1.2%" },
    { "sector": "IT",          "outlook": "BULLISH",  "reason": "INR weak, exports benefit" },
    { "sector": "Oil & Gas",   "outlook": "BEARISH",  "reason": "Crude down" },
    { "sector": "Auto",        "outlook": "NEUTRAL",  "reason": "Mixed signals" }
  ],

  "picks": [
    {
      "symbol": "INDIGO",
      "catalyst": "Crude oil -1.2%",
      "logic": "IndiGo's largest cost is aviation turbine fuel. A 1%+ overnight drop in crude reduces ATF costs and typically moves the stock 1.5–2.5% at NSE open.",
      "watch_zone": { "low": 4850, "high": 4920 },
      "target_pct": 2.5,
      "stop_loss": 4800,

      "actual_open": 4905,
      "actual_close": 4990,
      "actual_pct_change": 1.73,
      "hit_target": false
    }
  ],

  "overall_mood": "BULLISH",

  "risks": [
    "RBI surprise rate decision",
    "Global risk-off if US jobs data disappoints"
  ],

  "eod_updated": true,
  "eod_summary": "INDIGO +1.73% (target missed, direction correct)"
}
```

### Field Reference

| Field | Type | Set by | Notes |
|-------|------|--------|-------|
| `date` | string | Morning agent | ISO 8601 date `YYYY-MM-DD` |
| `day` | string | Morning agent | Full weekday name |
| `snapshot.*` | object | Morning agent | Macro indicators (GIFT Nifty, S&P 500, Crude, USD/INR, Gold, India VIX) |
| `snapshot.*.value` | number | Morning agent | Absolute price |
| `snapshot.*.change_pct` | number | Morning agent | % change from prior close |
| `snapshot.india_vix.regime` | string | Morning agent | `LOW`/`NORMAL`/`ELEVATED`/`EXTREME` — fixed bands, see morning-agent-prompt.md "Volatility Regime" |
| `fii.net_cr` | number | Morning agent | FII net in crores (positive = buying) |
| `fii.direction` | string | Morning agent | `"buying"` or `"selling"` |
| `news[]` | array | Morning agent | 3–5 items typical |
| `news[].sentiment` | string | Morning agent | `"bullish"`, `"bearish"`, or `"neutral"` |
| `sector_outlook[]` | array | Morning agent | `outlook`: `"BULLISH"`, `"BEARISH"`, `"NEUTRAL"` |
| `picks[]` | array | Morning agent | 2–4 items typical |
| `picks[].watch_zone` | object | Morning agent | Entry zone `{low, high}` |
| `picks[].target_pct` | number | Morning agent | Expected % move from watch zone low |
| `picks[].stop_loss` | number | Morning agent | Absolute price |
| `picks[].actual_open` | number | Evening agent | NSE opening price |
| `picks[].actual_close` | number | Evening agent | NSE closing price |
| `picks[].actual_pct_change` | number | Evening agent | `(close-open)/open × 100` |
| `picks[].hit_target` | boolean | Evening agent | `actual_pct_change >= target_pct * 0.75`. Assumes `target_pct > 0` (long-only picks) — would compute backwards for a bearish/short pick, but every historical pick has been long-only by convention and the morning prompt never instructs a bearish pick, so this hasn't fired in practice. Flagged here, not fixed — fix it if that convention ever changes. |
| `picks[].direction_correct` | boolean | Evening agent | `(actual_pct_change > 0) == (target_pct > 0)` — added 2026-10. A looser, less-noisy signal than `hit_target`; this is what the strategy review (§17) actually learns from. |
| `overall_mood` | string | Morning agent | `"BULLISH"`, `"BEARISH"`, `"CAUTIOUS"`, `"NEUTRAL"` |
| `risks[]` | array | Morning agent | String array |
| `eod_updated` | boolean | Evening agent | `true` after EOD run |
| `eod_summary` | string | Evening agent | Human-readable EOD recap |

### Index File (`data/index.json`)

```json
["2026-06-16","2026-06-17","2026-06-18","2026-06-19","2026-06-20","2026-06-23","2026-07-03"]
```

Plain sorted array of date strings (ISO 8601). One entry per trading day. Sorted ascending. New dates appended by the relay's morning write, deduplicated and re-sorted before writing.

---

## 10. Repository Structure

```
stock-intelligence/
│
├── data/                          ← Data layer (JSON files)
│   ├── index.json                 ← Sorted array of all briefing dates
│   ├── 2026-06-16.json            ← Per-day briefing + actuals
│   ├── 2026-06-17.json
│   └── ...
│
├── docs/                          ← GitHub Pages root
│   ├── index.html                 ← SPA shell (header, tabs, main, footer)
│   ├── style.css                  ← All styles (dark/light, responsive)
│   └── app.js                     ← All JavaScript (~700 lines, no framework)
│
├── cloudflare-worker/             ← Relay source — TRACKED, no secrets in it (§5)
│   ├── src/index.js               ← The Worker itself
│   ├── wrangler.toml              ← Deploy config (workers_dev on, preview_urls off)
│   └── README.md
│
├── .github/
│   └── workflows/
│       └── pages.yml              ← Deploy docs/ to GitHub Pages on push
│
├── .gitignore                     ← agents/, *.txt, local relay secrets (below)
├── README.md
└── ARCHITECTURE.md                ← This file

─── Git-ignored (local only) ──────────────────────────────────────────

agents/
├── morning-agent-prompt.md        ← Full morning prompt + credentials
└── evening-agent-prompt.md        ← Full evening prompt + credentials

telegram-bot.txt                   ← Bot token reference
relay-secret.local.txt             ← Copy of the Worker's RELAY_SECRET value
cloudflare-deploy-log.txt          ← Local record of the Pipedream->Worker migration
```

**What is git-ignored and why:**

| Path | Contains | Why ignored |
|------|----------|-------------|
| `agents/` | GitHub PAT references, Telegram bot token, chat ID | Credentials must never enter version history |
| `telegram-bot.txt` | Bot token | Credentials |
| `relay-secret.local.txt` | `RELAY_SECRET` value | Must match what the Worker was deployed with; a credential |
| `cloudflare-deploy-log.txt` | Deploy history, no live secret values | Kept local for the user's own record, not meant to be public |

Note `cloudflare-worker/` itself is **not** ignored — unlike the old `pipedream-workflow.js`,
the Worker's source has no secrets embedded in it (`GITHUB_PAT` and `RELAY_SECRET` are set via
`wrangler secret put`, encrypted at rest on Cloudflare's side), so there is nothing to hide by
keeping it out of git.

---

## 11. Key Design Decisions

### Decision 1: Zero-infrastructure, no servers

**Chosen:** Claude.ai cloud routines + a stateless relay (Cloudflare Worker) + GitHub Pages + raw.githubusercontent.com

**Rejected:** VPS/EC2 running a cron job + Python script

**Reasoning:** A server requires maintenance, monitoring, patching, and costs money. The cloud routine approach runs entirely on existing subscriptions. The operational overhead on a personal project is near zero.

---

### Decision 2: An authenticated relay for GitHub write access

**Chosen:** Agent → relay (HTTP POST, secret-header auth) → GitHub API

**Rejected:** (a) Direct GitHub API from agent, (b) GitHub Actions triggered via repository_dispatch

**Reasoning:** Anthropic's proxy blocks all `api.github.com` write operations. This is a hard constraint, not configurable — though it has not been retested since launch; if it were lifted, option (a) becomes viable and the whole relay could be deleted. To retest: have either agent attempt a direct authenticated `PUT` to `api.github.com/repos/.../contents/data/_proxytest.json` during a manual run and see whether it still 403s. Option (b) was also blocked because triggering a GitHub Action requires a POST to `api.github.com/repos/.../dispatches` — the same blocked endpoint.

**Implementation history:** the relay ran on **Pipedream** from launch (2026-06) until 2026-09-14, then migrated to a **Cloudflare Worker**. Two concrete failures drove the move, both documented in §13 F7:
- Pipedream's free-tier credits were being consumed by normal operation plus the debugging traffic generated while diagnosing the 2026-07/08 outage, trending toward half-used.
- Pipedream's HTTP trigger has a response-mode setting that silently defaults to a canned `200 {"success":true}` unless explicitly switched to "return a custom response." This was the root mechanism that let the 37-day outage (F7) go undetected, and it produced a second false alarm on 2026-09-07 even after the switch was believed to be made.

A Cloudflare Worker has no equivalent footgun: returning a `Response` object *is* the response,
so there is no default to silently fall back to. The Pipedream workflow was deleted on
2026-09-26 after the Worker had run cleanly in production for two full weeks. See §5 for the
current relay's full specification.

---

### Decision 3: Per-day files over single monolithic JSON

**Chosen:** `data/YYYY-MM-DD.json` + `data/index.json`

**Rejected:** Single `data/briefings.json` append-only array

**Reasoning:** The evening agent needs to update one entry in the dataset. With a monolithic array, it would need to: read the full file, parse it, find today's entry, merge in actuals, serialize the whole array, and write it back. With per-day files, the evening agent overwrites exactly one file. Simpler, no merge risk, and the index grows by only one date string per day.

---

### Decision 4: raw.githubusercontent.com for reads, the relay for writes

**Chosen:** Split read/write paths — reads via CDN, writes via the relay (§5)

**Rejected:** All reads/writes through GitHub API

**Reasoning:** `raw.githubusercontent.com` is not blocked by Anthropic's proxy and requires no authentication for public repos. It's also faster (CDN) and more reliable than the GitHub REST API for read operations. The asymmetric design (CDN reads, relay writes) cleanly works within the constraints. Note the relay itself does **not** follow this rule internally — it reads `index.json` through the authenticated Contents API rather than the CDN, specifically to avoid the CDN's ~5-minute staleness window (§5.3).

---

### Decision 5: urllib, not requests

**Chosen:** `urllib.request` (Python stdlib)

**Rejected:** `requests`, `httpx`, or other third-party libraries

**Reasoning:** Cloud agent execution environments have Python available but may not have third-party packages pre-installed. `urllib` is always available with no installation step. The slight verbosity is acceptable for scripts that are 10–15 lines long.

---

### Decision 6: Two-part heredoc blocks

**Chosen:** Part A writes JSON to temp file; Part B reads file and POSTs

**Rejected:** Single Python block where agent fills in a variable

**Reasoning:** When prompted to substitute a dict literal, Claude sometimes writes a descriptive variable name (`entry = today_briefing_data`) instead of the actual computed values. This causes a `NameError` at runtime. The agent then interprets the Python error as a GitHub proxy block (since the POST never happens), reporting the wrong failure mode. The two-part pattern forces actual JSON in Part A (where the agent can write free-form) and keeps Part B as fixed, agent-unmodified code.

---

### Decision 7: No `parse_mode` in Telegram

**Chosen:** Plain text messages, no `parse_mode` parameter

**Rejected:** `parse_mode=HTML` for bold/italic formatting

**Reasoning:** Telegram's HTML parser is strict. The ampersand in "S&P 500" caused Telegram to return HTTP 400 ("Bad Request: can't parse entities"). Escaping all such characters in the agent's output is fragile — the agent may forget, and the failure mode (silent message drop) is hard to debug. Plain text is less pretty but never breaks.

---

### Decision 8: LightweightCharts for Performance tab

**Chosen:** TradingView LightweightCharts v4 (CDN)

**Rejected:** Chart.js, D3.js, Recharts

**Reasoning:** LightweightCharts is purpose-built for financial time-series. It renders candlestick, line, and histogram series with correct financial conventions (time axis, price scale) and is far smaller than D3. The standalone bundle from unpkg.com works without a build system.

**Known quirk:** `autoSize: true` measures the container at render time. If the chart is inside a hidden tab (display: none), the measured size is 0×0 and charts appear invisible. Fixed by deferring `renderCharts()` to the tab `click` event rather than on initial page load.

---

## 12. Hard Constraints

These are immovable limitations of the current environment that shaped every design decision:

| Constraint | Impact | Mitigation |
|------------|--------|------------|
| Anthropic proxy blocks `api.github.com` writes (HTTP 403) | Agents cannot write directly to GitHub | Relay (Cloudflare Worker, §5) — unretested whether still true, see §11 Decision 2 |
| Anthropic proxy blocks `api.telegram.org` by default | Agents cannot send Telegram messages | Add to egress allowlist in claude.ai/code environment settings |
| `raw.githubusercontent.com` is not blocked | CDN reads are unaffected | Used for all data reads |
| Cloud agent env may lack third-party Python packages | Cannot assume `requests`, `httpx`, etc. | stdlib `urllib` only |
| Telegram message limit: 4096 characters | Full brief cannot fit in one message | Split into two Telegram messages |
| `parse_mode=HTML`: strict entity parsing | `&` in "S&P 500" breaks Telegram | No `parse_mode`; plain text only |
| claude.ai routines: no persistent state between runs | Agents cannot remember previous output | All state lives in GitHub data files; agents re-read as needed |
| Multiple GitHub accounts (personal + company) | Cannot use claude.ai's `add_repo` OAuth integration | GitHub PAT held as a Cloudflare Worker secret instead |

---

## 13. Known Failure Modes & Mitigations

### F1: Yahoo Finance API unavailable

**Symptom:** Morning snapshot values missing or stale.

**Frequency:** Likely underestimated prior to 2026-11-06 — see F2's root cause. The same
missing-`User-Agent` bug that caused 27% of evening EOD runs to fail almost certainly hit
morning's snapshot fetches too, just less visibly: WebSearch can usually still find a major
global macro figure (crude oil, S&P 500) same-day, which masked the underlying fetch failure
in a way it couldn't for NSE small/mid-cap closing prices. "Rare" was never verified — the
real frequency is unknown, because a masked failure doesn't show up as a missing field.

**Mitigation:** The morning agent prompt instructs Claude to WebSearch for the value if the
Yahoo API call returns an error. If all sources fail, the field is omitted (`null`) rather
than blocking the entire brief. STEP 1 and STEP 3B both now carry an explicit
`User-Agent: Mozilla/5.0` requirement on every Yahoo fetch (added 2026-11-06, same fix as F2).

---

### F2: NSE closing price unavailable (Yahoo Finance .NS)

**Symptom:** Evening agent cannot compute `actual_pct_change`.

**Frequency, corrected 2026-11-06:** this was never "occasional." A full scan of 67 trading
days found **18 (27%) had a scoring problem**, worsening sharply from late October onward —
5 of the 8 trading days immediately before this was found had failed completely. The original
"occasional, inconsistent coverage" framing was wrong; there were two concrete, fixable bugs.

**Root cause, found by testing live, not guessing:**
1. **Yahoo's v7 quote endpoint is permanently dead.** `401 Unauthorized`, from every network
   and header combination tried. Yahoo discontinued it — it was never a real fallback, it
   always failed and just wasted a step before WebSearch.
2. **Yahoo's v8 endpoint rejects any request with no `User-Agent` header** with an HTTP 429
   that is indistinguishable from genuine rate-limiting in the response text, but isn't one —
   it's an instant edge-level block. The evening prompt's fetch instructions never set one.
   Confirmed by direct A/B test: identical URL, identical moment — no header → `429`;
   `User-Agent: Mozilla/5.0` → clean `200` with real data, repeatably, across multiple symbols.
3. **A second, independent, pre-existing bug found while fixing the first:** the parsing
   instructions said to read the opening price from `meta.regularMarketOpen` — that field does
   not exist in this endpoint's response at all, confirmed empty on every symbol tested. It
   hadn't caused visible damage (a scan of all historical entries found zero picks with a real
   `actual_close` but a null `actual_open`), most likely because the agent silently worked
   around the instruction when it noticed the field was missing — the same kind of
   undocumented improvisation that motivated formalizing STEP 2B. The real OHLC values are in
   `indicators.quote[0].open`/`close`, not `meta`.

**Mitigation:** evening prompt STEP 2 is now a fixed Python block (not prose + illustrative
curl, which is partly how the missing header went unnoticed for this long) — Yahoo v8 with
the header, correct field path, straight to WebSearch on failure. Two-source fallback instead
of three; the dead v7 source was removed rather than kept as false reassurance:
1. Yahoo Finance v8 chart API, with `User-Agent: Mozilla/5.0`
2. WebSearch (`"SYMBOL NSE closing price today"`)

If both fail for **one** symbol (others fine), that pick's actual fields remain `null`
and `hit_target` is not set — the entry still writes, `eod_updated: true`, the dashboard
renders that pick as "Pending".

If both fail for **every** symbol *and* the Nifty 50 fetch also fails (added 2026-10-23,
evening prompt STEP 2B, after this happened for real on 2026-10-22 — Yahoo 429'd everything
including the index itself) — that combination means a systemic data-source outage, not one
bad ticker, and the entry is **not written at all**. `eod_updated` stays `false`, which is
deliberately better than writing nulls across the board: a null-everywhere write with
`eod_updated: true` would be permanently stuck "Pending" forever (the idempotency check at
Step 1 blocks any future run from revisiting a day once `eod_updated` is `true`). Leaving it
`false` keeps the day recoverable by a manual re-run once the data source is actually back.
A `⚠️ EOD NOT SCORED` Telegram message explains why, instead of the usual recap.

---

### F3: Relay invocation fails

**Symptom:** JSON not written to GitHub; dashboard not updated.

**Frequency:** Rare. On Pipedream this category included the response-mode footgun described in F7; on the Cloudflare Worker (current, since 2026-09-14) the Worker itself cannot silently fail — see §5.3. Remaining causes are a dead `GITHUB_PAT` secret (§15.6) or a genuine Cloudflare outage.

**Mitigation:** The agent trusts the relay's receipt (`ok === true` with a commit sha in `day`) as ground truth and prepends `⚠️ GITHUB WRITE FAILED: …` to the Telegram brief on anything else, while still sending the brief. If the morning write fails, the evening agent's read step 404s and it sends `⚠️ EOD SKIPPED` rather than stopping silently.

> **Correction (2026-08-21):** this section previously claimed failures "are surfaced in the routine's execution log on claude.ai/code." That was technically true and practically useless — nobody reads the execution log, and it is exactly why F7 ran undetected for 37 days. Alerts now go to Telegram, which is read daily.

**Manual recovery:** POST directly to the relay with the correct JSON payload and the `X-Relay-Secret` header (§15.5), or run the appropriate Part B Python block locally.

---

### F4: GitHub API rate limit

**Symptom:** The relay's GitHub API calls return HTTP 429 or 403.

**Frequency:** Unlikely (2 writes/day vs. 5,000 write requests/hour limit for authenticated PATs — this is the Worker's own authenticated quota, distinct from the 60/hour unauthenticated per-IP limit discussed in F7).

**Mitigation:** Not needed at current scale.

---

### F5: Agent produces malformed JSON in Part A

**Symptom:** Part B `json.load()` raises `JSONDecodeError`; the relay never gets called.

**Frequency:** Rare — Claude claude-sonnet-4-6 produces valid JSON reliably.

**Mitigation:** The execution log shows the heredoc content. If malformed, trigger the routine manually after correcting the prompt, or run the write block locally.

---

### F6: Telegram network allowlist not set up

**Symptom:** Telegram messages fail silently; Python block prints `ERROR: <urlopen error ...>`.

**Frequency:** Only happens when the cloud environment is new or re-created.

**Mitigation:** Add `api.telegram.org` to the network egress allowlist in claude.ai/code → Settings → Environment (env ID: `env_01F43Fu7teMY2kT4rS1cdDWn`).

---

### F7: GitHub PAT expires

**Symptom:** Morning Telegram briefs keep arriving on schedule, but the dashboard stops updating and the EOD recap stops entirely.

**Frequency:** Every 30 days by design — the PAT is deliberately short-lived to cap exposure if it leaks. This is the single most likely cause of a pipeline stoppage.

**Why the symptoms look unrelated:** the Telegram send is independent of the GitHub write, so the brief still goes out. The evening agent then reads today's per-day file from `raw.githubusercontent.com`, gets a 404 because the morning write never landed, and stops. One dead token produces three apparently separate symptoms.

**This happened:** the PAT expired on 2026-07-16 and the outage ran undetected until 2026-08-21 — 37 days, ~26 trading days of data permanently lost. The failure was invisible because the Pipedream relay logged GitHub's status code and then returned `{ok:true}` regardless, and the evening prompt's rule on a 404 was "stop, do nothing".

**Mitigation (all four are live):**
1. The relay (now a Cloudflare Worker, see §5) checks every GitHub response and returns an explicit non-2xx on failure, so the agent's `urllib` raises. Unlike the old Pipedream relay, every code path returns real JSON — there is no silent default response it can fall back to.
2. Both agents **trust the relay's receipt as ground truth**: `ok:true` with a `day` commit sha means GitHub's own PUT already returned 2xx for that write, which is proof the file landed. Anything else — `ok:false`, a non-2xx, a malformed receipt, a network error — raises the alert. The brief still sends either way; the alert never depends on the thing that broke.

   > **Design history, two corrections in a row:**
   > - *v1* trusted the relay's response body outright. Alerted falsely on 2026-09-07 — Pipedream answered with HTML instead of JSON (the custom-response trigger setting was never actually enabled) and `json.loads()` threw, even though the write had succeeded.
   > - *v2* stopped trusting the receipt and instead re-verified with a second, **unauthenticated** `GET` to `api.github.com` after every POST. That call shares GitHub's 60-requests/hour **per-IP** limit with every other agent running on the same cloud sandbox IP. It alerted falsely again on 2026-10-01 — the EOD write landed fine, but the unrelated verify call got rate-limited and returned 403.
   > - *v3 (current)* trusts the relay's receipt again, but this time it's sound: the relay is a Cloudflare Worker with no silent-default failure mode (every path returns explicit JSON, point 1 above), and the commit sha it returns only exists because GitHub's authenticated PUT already confirmed the write. A second unauthenticated read-back adds a new false-alarm surface without adding real certainty — removed.
3. The relay reads `Github-Authentication-Token-Expiration` off any authenticated response and returns `token_days_left`; the brief carries a `🔑 GitHub token expires in N day(s)` line from 7 days out. Nothing is hardcoded, so this survives rotation with no maintenance.
4. The dashboard shows a staleness banner once the newest briefing is 3+ trading days old, which also covers the case where the routine itself stops running and no agent is alive to send an alert.

**Recovery:** rotate the token per §15.6. The next scheduled run recovers on its own; days in the gap are not recoverable, as the agents are stateless and nothing queues.

---

### F8: NSE holiday — no awareness, total silence

**Symptom:** No morning brief, no Telegram message at all (not even an alert), and the evening
agent correctly found nothing to update and correctly said nothing either — "correctly" by its
own rule at the time, "silently" from the user's side, indistinguishable from a real failure.

**This happened:** 2026-10-20 was Dussehra, an NSE trading holiday. The Mon–Fri cron schedule
has no concept of exchange holidays, so the morning routine ran on schedule with zero
instruction for "the market is closed today." Whatever happened inside that run — crashed
early reasoning about stale/absent market data, or something else — left no trace on the
GitHub side: `data/2026-10-20.json` was never created, meaning the failure (if it was one)
happened before Step 5, earlier than every alert mechanism built for F3/F7 can reach. The
evening agent's own `STATUS: NO_MORNING_BRIEF` rule then did exactly what it was told —
"stop, do nothing" was correct for a genuine missing-brief case at the time, but gave no way
to tell a holiday apart from an actual outage.

**Frequency:** ~15 trading days a year (NSE's published holiday count), concentrated around
major festivals — several in close succession around Diwali specifically.

**Mitigation:** Both agents gained a **STEP 0**, run before anything else, checking today's IST
date against an explicit, dated 2026 NSE holiday table (identical copy in both prompts — see
each prompt's STEP 0 for the full list and sourcing). On a listed date, each agent sends one
short, clearly non-alarming Telegram message (🎉, not ⚠️ — deliberately distinct from a failure
alert) and stops before attempting any data gathering or GitHub write. The evening agent's
missing-brief alert (F3 pattern) is now conditioned on Step 0 *not* already having explained
the day — a holiday no longer triggers a false "write failed" alarm, but anything else missing
still does, unconditionally.

**Known limit, by design:** the table only catches *listed* closures. An unlisted or surprise
closure (an emergency circuit halt, an unannounced exchange outage) still falls through to the
old F3-era silent gap — deliberately: the safer default on an unrecognized date is to proceed
normally (worst case, a slightly confused brief on a day markets turn out to be shut) rather
than guess at a closure and risk skipping a real trading day.

**Known limit, needs yearly maintenance:** the table is hardcoded per calendar year and will be
empty — and therefore silently inert, not broken — for 2027 onward until manually refreshed.
Nothing currently reminds anyone to do this; it will simply stop helping, the same way it never
helped before 2026-10-21.

---

## 14. Cost Breakdown

| Component | Service | Tier | Cost |
|-----------|---------|------|------|
| AI reasoning (both agents) | Claude claude-sonnet-4-6 | Claude Max subscription (already paid) | ₹0/month incremental |
| Scheduling (cloud routines) | claude.ai/code | Included in Claude Max | ₹0/month |
| Data relay | Cloudflare Workers | Free tier (100,000 requests/day; uses ~2/day) | ₹0/month |
| Data storage | GitHub | Free tier | ₹0/month |
| Dashboard hosting | GitHub Pages | Free tier | ₹0/month |
| Market data | Yahoo Finance | Free (unofficial API) | ₹0/month |
| News feed | ET Markets RSS | Free | ₹0/month |
| Web search | Anthropic-bundled WebSearch | Included in agent execution | ₹0/month |
| Notifications | Telegram Bot API | Free | ₹0/month |
| **Total** | | | **₹0/month** |

**Sustainable limits:** The system generates ~2 relay invocations per weekday (40–44/month) against Cloudflare Workers' 100,000/day free limit — roughly 0.002% of the quota. GitHub Pages and raw.githubusercontent.com have no practical limits for this traffic volume. There is no realistic path to needing a paid tier for this workload. (Under the previous Pipedream relay, the same ~44/month sat against a 100/day — not /month — free-invocation limit; still comfortable, but the headroom is now roughly three orders of magnitude larger.)

---

## 15. Operations Guide

### 15.1 Routine URLs

| Routine | URL |
|---------|-----|
| Morning agent | https://claude.ai/code/routines/trig_014yZyW2H8Mpq2GQeMsG5SDy |
| Evening agent | https://claude.ai/code/routines/trig_01FXHWTMHqss4oNU6b9KGJ1D |

The relay itself has no equivalent public dashboard link — its URL is a credential (§5.2).
Manage it at the Cloudflare dashboard → Workers & Pages → `stock-intel-relay`.

### 15.2 Manual Trigger

Both routines can be triggered manually from the routine page on claude.ai/code. Useful for:
- Testing after a prompt update
- Recovering from a missed run (e.g., if the agent failed due to a transient error)
- Generating a briefing for a day that was skipped

### 15.3 Updating Agent Prompts

1. Edit the relevant file locally:
   - `agents/morning-agent-prompt.md`
   - `agents/evening-agent-prompt.md`
2. Open the routine on claude.ai/code
3. Replace the prompt text with the updated version
4. Test by triggering manually

Prompts are not in git (credentials are embedded). Keep a local backup.

### 15.4 Updating the Dashboard

Dashboard files are in `docs/` and are version-controlled:

```
# Edit docs/app.js or docs/style.css or docs/index.html
git add docs/
git commit -m "feat: update dashboard ..."
git push origin main
# GitHub Action deploys automatically within ~60s
```

### 15.5 Adding a Missing Day Manually

If a routine missed a day (e.g., a system outage), you can manually create the missing JSON file:

1. Construct the JSON payload following the schema in Section 9
2. Either:
   - POST directly to the relay with `"action": "morning"` and the `X-Relay-Secret` header:
     ```bash
     curl -sS -X POST <RELAY_WEBHOOK_URL> \
       -H 'Content-Type: application/json' \
       -H "X-Relay-Secret: $(cat relay-secret.local.txt)" \
       -d '{"action":"morning","entry":{...}}'
     ```
   - Or `git add` the file at `data/YYYY-MM-DD.json` and update `data/index.json` by appending the date and sorting

### 15.6 Rotating Credentials

**GitHub PAT rotation — every 30 days.** Trigger: the `🔑 GitHub token expires in N day(s)` line appears at the top of the morning brief. Takes ~3 minutes.

1. github.com/settings/personal-access-tokens → **Generate new token**
   - Repository access: **Only select repositories** → `stock-intelligence`
   - Permissions → Repository → **Contents: Read and write**. Nothing else.
   - Expiration: **30 days**
2. From `cloudflare-worker/`:
   ```bash
   cd cloudflare-worker
   npx wrangler secret put GITHUB_PAT
   ```
   It prompts `Enter a secret value:` — paste the new token **there**, never on the command
   line itself (anything typed as an argument lands in shell history in plaintext). No
   redeploy needed; Worker secrets are read at runtime.
3. Verify — this writes nothing:
   ```bash
   curl -sS -X POST <RELAY_WEBHOOK_URL> \
     -H 'Content-Type: application/json' \
     -H "X-Relay-Secret: $(cat ../relay-secret.local.txt)" \
     -d '{"action":"test"}'
   ```
   Expect `{"ok":true,"action":"test","repo_status":200,"token_days_left":29}`. A
   `token_days_left` near 29 is the confirmation that the *new* token is live rather than the
   old one still cached. A `403 {"ok":false,"error":"forbidden"}` means the secret header is
   wrong, not the PAT — check `relay-secret.local.txt` matches what the Worker has.
4. github.com/settings/personal-access-tokens → revoke the old token.
5. Next morning: the `🔑` line is gone from the brief. That is the real all-clear.

The PAT exists in exactly one place — the Cloudflare Worker's `GITHUB_PAT` secret. It is
deliberately **not** in the agent prompts: the agents cannot write to `api.github.com` at all
(that is why the relay exists), so a PAT there would be dead weight and a third copy to leak.
Never paste it into a prompt or the worker source file.

**Telegram bot token rotation:**
1. Use BotFather (`/revoke`) to generate a new token
2. Update both agent prompts locally

### 15.7 Checking Execution Logs

Each routine execution on claude.ai/code shows full output including:
- Python heredoc stdout (prints the relay's receipt — `RELAY RECEIPT: {...}` — and `VERIFIED - commit <sha>` on success)
- Telegram send result
- Any error tracebacks

Access via: claude.ai/code → Routines → [routine name] → Execution history

For the relay side specifically: Cloudflare dashboard → Workers & Pages → `stock-intel-relay` →
**Logs** (live tail of recent invocations) or **Metrics** (request counts over time — useful for
confirming the agents are the only thing calling it; see F3 and the `test` action in §5.2 for a
write-free way to probe it manually).

---

## 16. Sequence Diagrams

### Morning Flow

```mermaid
sequenceDiagram
    participant R as Routine Scheduler
    participant A as Morning Agent (Claude)
    participant YF as Yahoo Finance
    participant ET as ET Markets RSS
    participant WS as WebSearch
    participant W as Cloudflare Worker (relay)
    participant GH as GitHub API
    participant TG as Telegram

    R->>A: Trigger at 08:00 IST (Mon-Fri)
    A->>YF: GET /v8/finance/chart (GIFT Nifty, S&P500, Crude, USD/INR, Gold)
    YF-->>A: Price data JSON
    A->>ET: GET RSS feed (economictimes.com)
    ET-->>A: XML news items
    A->>WS: Search "FII DII flows today NSE"
    WS-->>A: Net flow figures
    A->>WS: Search "macro events overnight"
    WS-->>A: Global cues
    Note over A: Analyze sector correlations<br/>Generate picks + sector outlook<br/>Compute overall_mood
    A->>TG: POST /sendMessage (market brief)
    TG-->>A: 200 OK
    A->>TG: POST /sendMessage (picks + sectors)
    TG-->>A: 200 OK
    Note over A: Write JSON to /tmp/today_entry.json
    A->>W: POST {action:"morning", entry:{...}}<br/>header X-Relay-Secret
    W->>W: validate secret header (403 + stop if wrong)
    W->>GH: GET /contents/data/2026-07-03.json (sha if rerun, else 404)
    GH-->>W: 404, or 200 + sha
    W->>GH: PUT /contents/data/2026-07-03.json
    GH-->>W: 201 Created (commit sha)
    W->>GH: GET /contents/data/index.json (content + sha)
    GH-->>W: 200 + current index + sha
    W->>GH: PUT /contents/data/index.json (appended + sorted)
    GH-->>W: 200 OK (commit sha)
    W-->>A: 200 {ok:true, day:"<sha>", index:"<sha>", token_days_left:N}
    Note over A: Trusts the sha as proof of landing —<br/>no separate read-back (see §13 F7)
```

### Evening Flow

```mermaid
sequenceDiagram
    participant R as Routine Scheduler
    participant A as Evening Agent (Claude)
    participant RAW as raw.githubusercontent.com
    participant YF as Yahoo Finance
    participant WS as WebSearch
    participant W as Cloudflare Worker (relay)
    participant GH as GitHub API
    participant TG as Telegram

    R->>A: Trigger at 15:45 IST (Mon-Fri)
    A->>RAW: GET /data/2026-07-03.json
    RAW-->>A: Morning entry JSON
    Note over A: Extract picks[] symbols
    loop For each pick symbol (e.g. INDIGO.NS)
        A->>YF: GET v8 chart API for SYMBOL.NS
        alt Success
            YF-->>A: OHLCV data
        else Fail
            A->>YF: GET v7 quote API for SYMBOL.NS
            alt Success
                YF-->>A: Quote data
            else Fail
                A->>WS: Search "SYMBOL NSE closing price today"
                WS-->>A: Price from search result
            end
        end
    end
    Note over A: Compute actual_pct_change<br/>Set hit_target boolean<br/>Build eod_summary string
    A->>TG: POST /sendMessage (EOD recap)
    TG-->>A: 200 OK
    Note over A: Write updated JSON to /tmp/today_entry.json
    A->>W: POST {action:"eod", entry:{...}}<br/>header X-Relay-Secret
    W->>W: validate secret header (403 + stop if wrong)
    W->>GH: GET /contents/data/2026-07-03.json (sha; 404 -> respond 404, no morning file)
    GH-->>W: 200 + file content + sha
    W->>GH: PUT /contents/data/2026-07-03.json (overwrite with actuals)
    GH-->>W: 200 OK (commit sha)
    W-->>A: 200 {ok:true, day:"<sha>", token_days_left:N}
    Note over A: Trusts the sha as proof of landing —<br/>no separate read-back (see §13 F7)
```

### Dashboard Load Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant GP as GitHub Pages (CDN)
    participant RAW as raw.githubusercontent.com (CDN)

    B->>GP: GET gahlautabhinav.github.io/stock-intelligence
    GP-->>B: index.html + style.css + app.js
    B->>RAW: GET /data/index.json?t=1751234567890
    RAW-->>B: ["2026-06-16",...,"2026-07-03"]
    par Parallel fetch all day files
        B->>RAW: GET /data/2026-06-16.json?t=...
        B->>RAW: GET /data/2026-06-17.json?t=...
        B->>RAW: GET /data/2026-07-03.json?t=...
    end
    RAW-->>B: All JSON files (in parallel)
    Note over B: Sort descending<br/>Render Today tab<br/>Render History tab<br/>Compute performance stats
    Note over B: setInterval: repeat every 5 min
```

---

## 17. Strategy Review Loop (Self-Improvement)

Added 2026-10-08. A weekly process that backtests this system's own pick history and feeds
sector-level confidence weights back into the morning agent's reasoning.

### 17.1 Why This Exists, and What It Deliberately Is Not

The request that triggered this was: *can this system learn, the way
[`karpathy/autoresearch`](https://github.com/karpathy/autoresearch) lets an agent iterate on
ML training runs overnight?* Worth being precise about what that project actually does, since
its exact mechanism does **not** transfer here:

`autoresearch` splits a fixed `prepare.py` (data + eval, agent never touches it) from an
agent-editable `train.py` (model/optimizer/training loop). Each cycle: propose an edit, run a
**5-minute training job**, measure a quantitative metric, commit if it improved or roll back —
roughly 12 experiments/hour, ~100 overnight.

That loop works because every experiment is cheap, fast, and independently scoreable against
a large, fixed, reusable dataset. None of that holds here:

- **One real experiment = one trading day.** There is no way to run 100 "picks" overnight
  against the actual future.
- **Backtesting the fixed historical picks over and over is itself the trap.** With ~100
  scored picks total, running "propose a reweighting → backtest → keep if better" many times
  against the *same* finite sample is p-hacking a small, noisy dataset, not discovering real
  structure — the opposite of `autoresearch`, where each run sees fresh data.
- **Markets are not stationary.** A correlation that held in June data isn't guaranteed to
  hold in October for structural reasons (regime change, a rate cycle, etc.) — unlike, say,
  next-token prediction on a frozen web-text corpus.

So the mechanism (fast iterate/measure/commit, many times a night) doesn't port. The *spirit*
does: a fixed, non-agent-editable evaluation harness; an agent-editable strategy layer the
harness doesn't touch; a running notes file the agent's own interpretation goes into (the
`program.md` analog) — just run weekly, against real-world feedback arriving at one data point
per trading day, not synthetic experiments arriving at 12/hour.

### 17.2 What Was Actually Wrong (checked before building anything)

Before adding any learning loop, the existing ~5% `hit_target` rate was diagnosed directly
against the real pick history (84 scored picks at the time):

```
median target_pct (what's needed):      3.20%
median actual_pct_change (what moves):  0.71%
bar to clear hit_target (75% of target): 2.40%
```

**The target was calibrated to roughly 4.5x a typical realized move.** A single NSE stock
moving 2.4%+ in a day purely on a macro catalyst is rare — so even a correctly-called sector
direction mostly read as a miss. Of the misses: 56% were wrong direction, 39% were *right
direction but missed only on magnitude*. That second number is a measurement-calibration
problem, not a reasoning-quality problem, and no learning loop should be built on top of a
success metric that's mostly measuring target inflation.

Separately: of 84 picks, 37 were direction-correct (44%) vs. 47 wrong (56%). At that sample
size this is statistically indistinguishable from a coin flip (z≈−1.1, not significant) — the
honest reading was "we cannot yet say the correlation rules have real edge, and we cannot say
they don't." Not a verdict either way; a reason to measure rather than guess.

**Fix applied:** `agents/morning-agent-prompt.md` STEP 3A now gives explicit target-sizing
guidance (0.8%–1.8% typical, >2.5% reserved for genuinely exceptional catalysts) grounded in
the measured realized-move distribution, instead of an unanchored "reasonable-sounding" number.
This alone should move `hit_target` from "measures target inflation" toward "measures whether
the call was actually good" — give it a few weeks of fresh data before trusting it again.

### 17.3 The Metric: `direction_correct`, Not `hit_target`

`hit_target` stays in the schema (dashboard accuracy stats still use it), but the strategy
review scores sectors on `direction_correct` (§9) instead — "did the stock move the called way
at all," independent of the magnitude-threshold noise described above. It's derived, not
stored-and-trusted: the backtest computes it fresh from `actual_pct_change`/`target_pct` signs
on every run, so it works identically on old picks (never had the field) and new ones (which do
carry it going forward, for transparency on the dashboard if that's ever built).

### 17.4 Bucketing: Sector, Not Individual Correlation Rule

The morning prompt's rulebook (STEP 2, §A–L) has 20–30 named micro-rules ("crude falls →
airlines bullish", etc.). At ~100 total picks, bucketing at that granularity means most buckets
never reach a trustworthy sample size. Picks are bucketed by **sector** instead (Airlines, IT
Services, Metals, …) via a static `SYMBOL_SECTOR` lookup table embedded in the backtest script,
hand-extracted from the rulebook's own symbol lists — not AI-guessed, and not regenerated
automatically, so it needs a manual update if the rulebook's symbol lists change materially.
Unmapped symbols fall into an `"Unspecified"` bucket rather than erroring.

The dashboard's Performance tab (`docs/app.js`) carries an identical `SYMBOL_SECTOR` copy,
JS-side, to compute the same per-sector Track Record directly in the browser rather than
shipping a precomputed backend file. It must be kept in sync by hand with the backtest's table
— both files say so in a comment at the table's definition. The dashboard additionally
normalizes the morning brief's free-text `sector_outlook[].sector` strings (which aren't drawn
from this table — they're the LLM's own daily wording, e.g. "OMC (HPCL/BPCL/IOC)") onto this
same canonical vocabulary via `normalizeSector()`, so the sector heatmap's row labels and its
Weight/Track Record columns refer to the same sector even though they come from different
underlying data.

### 17.5 Evidence Gating — Why There Is No Walk-Forward Split

A proper train/validation split was considered and dropped: with ~4 new picks/week, a 2-week
holdout is ~8 samples — not enough to validate anything, it would just be adding false rigor.
Instead, every sector bucket is scored against the **full history to date**, with:

- **`MIN_N = 8`** — buckets below this are left at weight `1.0` regardless of their point
  estimate. A sector at 0/2 is not "worse" than one at 4/8; it's unmeasured.
- **A 95% Wilson confidence interval**, not a bare win-rate. A sector only gets reweighted when
  its *entire* CI sits above or below the overall baseline rate for that run — the CI
  overlapping baseline means "no clear signal," explicitly, not silently rounded to neutral.
- **Weight bounds `0.5`–`1.5`**, capping how much any single week's evidence can move the
  needle.

This recomputes from scratch each week rather than maintaining running/smoothed state — simpler
than exponential decay, and the CI machinery already prevents a single noisy week from swinging
a bucket, so there's nothing smoothing would add.

### 17.6 Data Artifacts

| Path | Written by | Shape |
|---|---|---|
| `data/strategy/rule_weights.json` | Relay `strategy` action (§5.2) | `{"generated_at": "<ISO timestamp, server-side>", "weights": {"<sector>": <0.5-1.5>, ...}}` |
| `data/strategy/STRATEGY_NOTES.md` | Relay `strategy` action, **append-only** | One `## <date>` entry per review, oldest first. Never overwritten — it's the audit trail, including weeks where nothing changed. |
| `data/strategy/accuracy_history.json` | Relay `strategy` action, optional `accuracy_entry` field | `[{"date": "<server-side, YYYY-MM-DD>", "n": <int>, "correct": <int>, "accuracy_pct": <float>}, ...]`, one point per weekly review, re-running the same week replaces that week's entry rather than appending a duplicate. Backfilled 2026-12-18 from the first 7 reviews' own printed accuracy lines in `STRATEGY_NOTES.md` (git history of this file has the backfill as its own commit). Charted on the dashboard as "Weekly Backtest Accuracy" — the one chart that answers "is this actually getting better," against a 50% coin-flip reference line. |

All three live under `data/strategy/`, tracked in git like the rest of `data/`.

### 17.7 The Weekly Agent

`agents/strategy-agent-prompt.md` (gitignored, same credential pattern as morning/evening —
Telegram token + chat ID + `RELAY_SECRET`, **no GitHub PAT**, consistent with §5's "the PAT
lives in exactly one place"). Four steps:

1. **Fixed backtest** (agent must not modify) — fetches `data/index.json` + every `data/*.json`
   via `raw.githubusercontent.com`, computes the per-sector report described above, prints
   `PROPOSED_WEIGHTS_JSON` plus a few verbatim miss examples per flagged sector.
2. **Agent interprets** — may look at the printed miss examples for a flagged sector and note a
   grounded pattern if one is visible (e.g. "misses cluster on the USD/INR rule specifically").
   Defaults to accepting the mechanical proposal; overriding it needs a stated reason, not a
   hunch — the evidence gate in step 1 already guards against small-sample noise.
3. **Fixed write** (agent must not modify) — POSTs
   `{action:"strategy", rule_weights, notes_append, accuracy_entry}` to the relay with the
   secret header (`accuracy_entry` is `{n, correct, accuracy_pct}`, pasted verbatim from Step
   1's own `ACCURACY_ENTRY_JSON:` print line, never hand-retyped), trusts the receipt's commit
   shas as ground truth (same pattern as morning/evening post-F7, §13), writes
   `/tmp/gh_status.txt` on failure.
4. **Telegram summary** — always sent, `⚠️` prepended on failure. Same "alert must never depend
   on the thing that broke" rule as the daily agents.

**Schedule:** Saturday 10:00 IST (`30 4 * * 6`), a non-trading day with a comfortable buffer
before Monday 08:00. Creating this routine on claude.ai/code is a manual step — not automatable
from here; paste the prompt file's contents the same way the morning/evening routines were set
up (§15.3), update the routine-ID table below once created.

| Routine | URL |
|---|---|
| Strategy review (weekly) | *not yet created — add the ID here once the routine exists* |

### 17.8 The Morning Agent's Side: Reading the Weights

`agents/morning-agent-prompt.md` STEP 2C (new, between the dynamic-analysis step and pick
selection) reads `data/strategy/rule_weights.json` via `raw.githubusercontent.com`
(cache-busted, same as the index-read pattern elsewhere), fails open to "no bias" if the file
doesn't exist yet or the read fails, and is explicitly **guidance for judgment, not a hard
filter** — a weight never blocks a pick, it shifts how much a borderline catalyst should lean
toward or away from a sector with a measured track record.

### 17.9 Honest Limits

- **This will not visibly improve anything for weeks.** At ~100 samples and ~4/week, most
  sectors sit below `MIN_N` for a long time yet. The infrastructure is built now; the payoff is
  gradual by construction, not a switch that flips.
- **The sector table is a one-time hand extraction**, not derived automatically — it will drift
  from the rulebook if STEP 2's symbol lists change and nobody updates it. No automation
  currently catches that drift.
- **This system now actively optimizes pick accuracy.** That's a reversal of the original
  product stance ("success is awareness, not the scoreboard") — see PRODUCT.md, updated
  alongside this feature at the same time, same date.

---

*Stock Intelligence PA — Architecture Reference v1.0*
*System operational since 2026-06-16. Architecture finalized 2026-07-03. Strategy review loop added 2026-10-08.*
