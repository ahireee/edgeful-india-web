# Edgeful · India — The Probability Almanac

A probability layer for Indian markets. Pre-computes historical probabilities
for recurring intraday setups — gap fills, opening-range breakouts,
initial-balance breaks, prior-day pivots — across **NIFTY**, **BANKNIFTY**,
and the ten most liquid NIFTY constituents.

**Live:** https://edgeful.yashahire.com

> Every setup is a distribution. The question is which one, and how often it has paid.

## What it covers

- **Instruments:** NIFTY, BANKNIFTY, RELIANCE, HDFCBANK, ICICIBANK, INFY, TCS, LT, ITC, BHARTIARTL, SBIN
- **Setups:** Gap Fill, Opening Range Breakout, Initial Balance Break, Prior-Day Pivot, plus a few more
- **Lookback:** 180 trading days, rolling
- **Source:** Upstox API, 1-minute bars
- **Reports:** 6 setup categories, each with bucketed probability tables

## Stack

- Single-page HTML/CSS/JS — editorial almanac aesthetic (Fraunces serif + JetBrains Mono + Newsreader body)
- Static `ticker.json` for the live ticker (refreshed by a Python job)
- Optional Cloudflare Worker for live ticker (`ticker.edgeful.yashahire.com`)
- Pre-computed probability data baked into the HTML at build time

## Run locally

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Static. Cloudflare Pages.

```bash
wrangler pages deploy . --project-name=edgeful --branch=main
```

---

Built by [Yash Ahire](https://yashahire.com).
