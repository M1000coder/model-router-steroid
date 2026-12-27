# 🧭 Model Router Steroid

**Send each prompt to the cheapest model that can do it.**

Built for teams mixing small and frontier models: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Routing rules** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Model Router Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Blended cost per 1M tokens: Small share (%) = 70, Small price (€) = 0.4, Big price (€) = 6 → **2.08 €**
- Monthly routing saving: Tokens per month (millions) = 900, Saving per 1M (€) = 3.2 → **2,880.00 €/month**
- Escalation rate: Escalated calls = 120, Total calls = 2000 → **6.00 %**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/model-router-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Routing rules board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Blended cost per 1M tokens** (€)
- **Monthly routing saving** (€/month)
- **Escalation rate** (%)
- **Average latency** (ms)
- **Quality retained** (%)
- **Budget runway** (days)
- **Calls fitting budget** (calls)
- **Cache saving share** (%)
- **Fallback headroom** (%)
- **Cost per successful task** (€)
- **Small-model share target** (%)
- **Router overhead share** (%)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
