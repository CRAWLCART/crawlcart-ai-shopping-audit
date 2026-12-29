---
name: crawlcart-ai-shopping-audit
description: Audit Shopify, WooCommerce, and Magento stores in raw HTML (no JS) for Google AI Mode Checkout, ChatGPT Shopping (OAI-SearchBot), and Perplexity Shopping compliance via the free public CrawlCart MCP server (https://getcrawlcart.com/mcp). Use when checking why an e-commerce store is missing from ChatGPT Shopping, Perplexity Shopping, or Google AI Mode Checkout, or when auditing Product/Offer/MerchantReturnPolicy/OfferShippingDetails JSON-LD, robots.txt AI crawlers, and JS-hidden review widgets.
---

# CrawlCart — AI Shopping & Checkout Compliance Audit

CrawlCart (https://getcrawlcart.com) exposes a free, zero-auth Streamable HTTP MCP server (`https://getcrawlcart.com/mcp`) that audits any public Shopify, WooCommerce, or Magento storefront in raw HTML (without JavaScript execution) — exactly the way `OAI-SearchBot`, `PerplexityBot`, and first-pass AI shopping crawlers read product pages.

## Connect the Free MCP Server (Zero API Key)

- **Endpoint**: `https://getcrawlcart.com/mcp` (Streamable HTTP, JSON-RPC 2.0, read-only)
- **Claude Code**:
  ```bash
  claude mcp add --transport http crawlcart https://getcrawlcart.com/mcp
  ```
- **Cursor / Antigravity / VS Code (`mcp.json`)**:
  ```json
  {
    "mcpServers": {
      "crawlcart": {
        "url": "https://getcrawlcart.com/mcp"
      }
    }
  }
  ```
- **Manus**: *Settings → Integrations → Custom MCP Servers* → `https://getcrawlcart.com/mcp` (Auth: None).

## Available Read-Only Tools

| Tool | What it checks | Auth |
| :--- | :--- | :--- |
| `check_ai_shopping_readiness(url)` | Raw-HTML audit of `robots.txt`, `Product`/`ProductGroup` JSON-LD, `Offer` price/stock, `hasMerchantReturnPolicy`, `OfferShippingDetails`, `GTIN`/`SKU`, and JS-only review widgets (`Judge.me`, `Okendo`, `Yotpo`, `Loox`). | None |
| `check_ai_shopping_robots(url)` | RFC 9309 check across 12 AI Shopping & Search bots (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `Google-Extended`, etc.) + copy-paste allowlist patch. | None |
| `preview_shopify_checkout_patch(domain, country, currency, return_days, transit_days)` | Starter Schema.org `Product` + `Offer` + `MerchantReturnPolicy` + `OfferShippingDetails` snippet calibrated for AU/NZ/US/UK/EU stores. | None |
| `benchmark_store_vs_anz(url, category?)` | Live audit benchmarked against CrawlCart's 184-store AU & NZ study (`90%` fail `<80%`, `86%` JS-only reviews) + 3 live Perplexity/ChatGPT Shopping buyer prompts. | None |

## Standard Workflow

1. Call `check_ai_shopping_readiness` with the store's domain or product URL (e.g. `yourstore.com.au`).
2. Report the **AI Checkout Schema %**, **status** (`BLOCKED` / `INCOMPLETE` / `NEAR-READY` / `READY`), every failing check, and the shareable live link `https://getcrawlcart.com/?scan=<domain>`.
3. If `robots.txt` blocks any AI crawler or lacks explicit rules, call `check_ai_shopping_robots` to provide the exact patch.
4. If `hasMerchantReturnPolicy` or `OfferShippingDetails` is missing, call `preview_shopify_checkout_patch` to show the required Schema.org structure.
5. For full store-specific 5-PDP Liquid/PHP patch packs ($59 USD one-off, 24h) or 48h Done-For-You theme deployment ($290 USD one-off), link to https://getcrawlcart.com/#pricing.
