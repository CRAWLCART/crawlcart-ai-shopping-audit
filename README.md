# CrawlCart — AI Shopping & Google AI Mode Checkout Compliance (MCP Server + Agent Skill)

> **Empirical AU & NZ Field Study (Dec 29, 2026 — 184 Live Stores Audited)**: **90%** of Australian & New Zealand e-commerce stores fail Google AI Mode Checkout schema checks (`<80%`), and **86%** hide their customer star ratings inside client-side JavaScript review widgets (`Judge.me`, `Okendo`, `Yotpo`, `Loox`) invisible to non-JS AI crawlers.

- **Free Web Scanner (2 seconds, zero signup)**: https://getcrawlcart.com
- **Full 184-Store AU/NZ Study**: https://getcrawlcart.com/au-ai-shopping-benchmark-2026
- **Public MCP Server (Free, Zero Auth)**: `https://getcrawlcart.com/mcp`
- **MCP Documentation**: https://getcrawlcart.com/mcp-docs

## Quick Install — Agent Skill (`skills.sh`)

```bash
npx skills add CRAWLCART/crawlcart-ai-shopping-audit
```

## Quick Install — MCP Server (Claude Code / Cursor / Antigravity / Manus)

### Claude Code
```bash
claude mcp add --transport http crawlcart https://getcrawlcart.com/mcp
```

### Cursor / Antigravity / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "crawlcart": {
      "url": "https://getcrawlcart.com/mcp"
    }
  }
}
```

## 4 Free Read-Only Tools Exposed by `https://getcrawlcart.com/mcp`
1. `check_ai_shopping_readiness(url)` — Full raw-HTML Product/Offer/ReturnPolicy/ShippingDetails/GTIN/AggregateRating + JS review widget audit.
2. `check_ai_shopping_robots(url)` — RFC 9309 check for 12 AI Shopping & Search crawlers (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `Google-Extended`, etc.).
3. `preview_shopify_checkout_patch(domain, country, currency, return_days, transit_days)` — Starter AU/NZ/Global Google AI Mode Checkout Schema.org patch.
4. `benchmark_store_vs_anz(url, category?)` — Compares your store against our 184-store AU/NZ cohort and returns 3 live Perplexity & ChatGPT Shopping buyer prompts.

## Live Verification Examples (Dec 29, 2026)
- `bellroy.com` → **0% BLOCKED** (`0` Product JSON-LD in raw HTML) — [Verify live](https://getcrawlcart.com/?scan=bellroy.com)
- `bonds.com.au` → **57% INCOMPLETE** (Missing Return/Shipping schema + JS-only Yotpo reviews) — [Verify live](https://getcrawlcart.com/?scan=bonds.com.au)
- `july.com` → **80% NEAR-READY** (Top 10% benchmark) — [Verify live](https://getcrawlcart.com/?scan=july.com)

---

Need full store-specific 5-PDP Shopify Liquid / WooCommerce patch files in 24h (**$59 USD one-off**) or Done-For-You 48h theme deployment (**$290 USD one-off, 100% source-verified refund guarantee**)? Visit https://getcrawlcart.com/#pricing or email `audit@getcrawlcart.com`.
