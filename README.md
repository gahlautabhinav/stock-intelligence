# Stock Intelligence PA

Pre-market intelligence system for NSE intraday trading. Delivers macro news analysis, sector-correlation picks, and end-of-day tracking automatically every weekday.

## Dashboard

**https://gahlautabhinav.github.io/stock-intelligence**

Editorial intelligence-briefing design (Wired-inspired), dark/light mode toggle:
- Morning brief with full news reasoning — click any story to expand analysis
- Sector outlook grid (BULLISH / BEARISH / NEUTRAL per sector)
- Pick cards with watch zone, stop loss, target, and actual outcome once market closes
- History tab: every past briefing, expandable
- Performance tab: weekly backtest accuracy trend (vs 50% baseline), per-stock win rate, avg move, TradingView charts (6 metrics incl. FII flow), sector outlook tracker with correlation map

## Schedule

| Time | Action |
|------|--------|
| **8:00 AM IST** | Morning agent gathers macro data, analyzes sector correlations, sends 2 Telegram messages, logs to GitHub |
| **3:45 PM IST** | Evening agent fetches NSE closing prices, logs actuals, sends EOD accuracy recap |
| **Always** | Dashboard auto-refreshes every 5 min from GitHub JSON |

## How It Works

```
Yahoo Finance (commodities + indices)  ──┐
ET Markets RSS (India business news)    ─┤
WebSearch (FII/DII, GIFT Nifty, macro) ─┤──► Morning Agent ──► Telegram (2 msgs)
                                         └──► Relay (Cloudflare Worker) ──► GitHub JSON

NSE closing prices (Yahoo Finance .NS) ──► Evening Agent ──► Telegram (EOD recap)
                                                         └──► Relay (Cloudflare Worker) ──► GitHub JSON

GitHub JSON ──► Dashboard (GitHub Pages) ──► Browser / phone
```

> **Why a relay?** Claude Code cloud agents run behind Anthropic's proxy which blocks direct GitHub API writes. A small Cloudflare Worker acts as the relay: the agent POSTs JSON to it with a secret header, and the Worker writes to GitHub outside the proxy. Source in `cloudflare-worker/` — full details in ARCHITECTURE.md §5.

## Sector Correlations

| Event | Bullish | Bearish |
|-------|---------|---------|
| Crude oil falls | Airlines, Paints, Tyres, Logistics, FMCG | OMCs, Upstream Oil |
| Crude oil rises | OMCs (HPCL, BPCL), Upstream (ONGC) | Airlines, Paints, Tyres |
| Dollar strengthens | IT (TCS, INFY, WIPRO), Pharma exporters | — |
| Dollar weakens | — | IT, Pharma exporters |
| US markets up | Broad market, Banking (FII flows) | — |
| US Nasdaq +1%+ | Indian IT (valuation re-rating) | — |
| China data strong | Metals (TATASTEEL, HINDALCO, VEDL) | — |
| RBI rate cut | Banks, NBFCs, Real Estate, Auto | — |
| Gold rises | MUTHOOTFIN, MANAPPURAM, TITAN | Broad market (risk-off) |
| FII buying >500 Cr | Large caps, Nifty 50 | — |
| Infra capex news | L&T, NTPC, IRCON, Capital Goods | — |
| Defense orders | HAL, BEL, BEML, COCHINSHIP | — |
| Good monsoon | FMCG rural, Fertilizers, Tractors | — |

## Repository Structure

```
stock-intelligence/
├── data/
│   ├── index.json           <- ordered list of all briefing dates
│   ├── 2026-06-16.json      <- one file per trading day
│   ├── 2026-06-17.json
│   ├── ...
│   └── strategy/            <- weekly strategy review (ARCHITECTURE.md §17)
│       ├── rule_weights.json       <- per-sector confidence multiplier (0.5-1.5x)
│       ├── STRATEGY_NOTES.md       <- append-only weekly review log
│       └── accuracy_history.json   <- one accuracy point per weekly review, charted on the dashboard
├── docs/                    <- GitHub Pages dashboard
│   ├── index.html
│   ├── style.css            <- Wired editorial design system
│   ├── app.js
│   └── favicon.ico / favicon.svg / favicon-16.png / favicon-32.png / apple-touch-icon.png
├── cloudflare-worker/       <- Relay source (tracked -- no secrets in it, see ARCHITECTURE.md §5)
│   └── src/index.js
├── .github/
│   └── workflows/
│       └── pages.yml        <- GitHub Pages deploy with correct permissions
├── .gitignore
└── README.md

[NOT in repo -- local only, contain credentials]
agents/
├── morning-agent-prompt.md
├── evening-agent-prompt.md
└── strategy-agent-prompt.md

relay-secret.local.txt       <- Worker's RELAY_SECRET value
```

## Cloud Agents

Managed via Claude Code routines (run on Anthropic cloud -- laptop does not need to be open):
- **Morning:** https://claude.ai/code/routines/trig_014yZyW2H8Mpq2GQeMsG5SDy
- **Evening:** https://claude.ai/code/routines/trig_01FXHWTMHqss4oNU6b9KGJ1D

## Data Format

Each per-day file (`data/YYYY-MM-DD.json`):

```json
{
  "date": "2026-06-16",
  "day": "Monday",
  "snapshot": {
    "gift_nifty": { "value": 23930, "change_pct": 0.31 },
    "sp500":      { "value": 7554,  "change_pct": 1.65 },
    "crude_oil":  { "value": 81.14, "change_pct": 0.48 },
    "usd_inr":    { "value": 94.75, "change_pct": -0.38 },
    "gold":       { "value": 4309,  "change_pct": -0.3 },
    "india_vix":  { "value": 14.2,  "change_pct": -1.1, "regime": "NORMAL" }
  },
  "fii": { "net_cr": 200, "direction": "buying" },
  "news": [{
    "headline": "...",
    "what_happened": "...",
    "why_it_matters": "...",
    "affected_stocks": ["INDIGO", "ASIANPAINT"],
    "sentiment": "bullish"
  }],
  "sector_outlook": [{ "sector": "Airlines", "outlook": "BULLISH", "reason": "Crude -5%" }],
  "picks": [{
    "symbol": "INDIGO",
    "catalyst": "...",
    "logic": "...",
    "watch_zone": { "low": 4850, "high": 4920 },
    "target_pct": 2.5,
    "stop_loss": 4800,
    "actual_open": 4905,
    "actual_close": 4880,
    "actual_pct_change": -0.5,
    "hit_target": false
  }],
  "overall_mood": "BULLISH",
  "risks": ["..."],
  "eod_updated": true,
  "eod_summary": "INDIGO -0.5%"
}
```

`data/index.json` is a simple sorted array of date strings:
```json
["2026-06-16", "2026-06-17", "2026-06-18", "2026-06-19", "2026-06-22", "2026-06-23"]
```

## Cost

Everything free:
- Claude agents: Claude Max subscription
- Data (Yahoo Finance, RSS, WebSearch): free
- GitHub repo + Pages: free
- Telegram bot: free
- Relay (Cloudflare Workers): free tier (100,000 requests/day, uses ~2/day)

**Total extra cost: Rs 0/month**

---

*Not financial advice.*
