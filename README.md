# Awesome B2B, AI RAG, Ads Spy & UAE Real Estate Apify Actors + n8n + MCP

A production-ready suite of **10 browserless & Playwright Apify Actors**, **6 plug-and-play n8n automation workflows**, and **Model Context Protocol (MCP)** configurations for Claude, Cursor, and autonomous AI agents.

## 1. Ready-to-Run Apify Actors (`Pay-Per-Event`, Free Demo Built-In)

| Tool | What It Extracts & Enriches | Pricing | Link |
| :--- | :--- | :---: | :--- |
| **Multi-ATS Jobs & Hiring Signals** | Greenhouse, Lever, Ashby, Workable & SmartRecruiters jobs + salaries + B2B sales signals | `$2.20 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/multi-ats-jobs-hiring-signals) |
| **B2B Contact + MX Email Validator** | 2-in-1 domain crawler (`/contact`, `/about`) + live DNS MX/SPF & disposable check | `$0.95 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/b2b-contact-email-validator) |
| **Unified Reviews & Churn Monitor** | Trustpilot + Apple App Store + Google Play reviews with `HIGH_CHURN_RISK` tags | `$0.45 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/unified-reviews-churn-monitor) |
| **YouTube Transcript & RAG Chunker** | 60s semantic Markdown paragraphs (`?t=Ns` links) + sponsor/affiliate URLs | `$0.65 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/youtube-transcript-rag-chunker) |
| **Reddit Buyer-Intent Lead Radar** | 0–100 Buyer-Intent scoring (`alternative to`, `recommend`) with archive fallback | `$0.90 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/reddit-buyer-intent-radar) |
| **eBay Sold Price Valuator** | IQR-trimmed median sold price, fair-value band & max flip buy price | `$1.80 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/ebay-sold-price-valuator) |
| **Google Ads Transparency Spy** | Browserless Google Ads RPC ranked by active days (`90d+` evergreen winners) | `$1.20 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/google-ads-transparency-spy) |
| **Meta Ad Library Winner Hunter** | FB & IG ads with Days Running, collation duplicates & funnel domain | `$0.55 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/meta-ads-library-winner-hunter) |
| **UAE Real Estate Deal Analyzer** | Dubai, Abu Dhabi & RAK listings with `AED/sqft` vs cohort median & gross yield | `$1.20 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/uae-real-estate-deal-analyzer) |
| **Amazon Revenue Intelligence** | 10 Amazon stores with Monthly Units Bought & Estimated Monthly Revenue | `$1.60 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/amazon-product-revenue-intelligence) |

## 2. Connect to Claude / Cursor / ChatGPT via MCP

Add `https://mcp.apify.com` to your `mcp_config.json` and ask your AI agent to run any of the Actors above:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## 3. Ready-to-Import n8n Templates

Import any `.json` file from `n8n-templates/` directly into n8n and replace `YOUR_APIFY_API_TOKEN`:
- `uae-below-market-deal-radar.json` — Every 6h scan for below-market Dubai Marina apartments.
- `b2b-hiring-signals-to-verified-contacts.json` — Detect companies hiring Sales/GTM roles and verify their contacts.
- `youtube-to-rag-markdown.json` — Turn YouTube videos into timestamped Markdown chunks for vector DBs.
- `reddit-buyer-intent-radar.json` — Monitor `r/SaaS` & `r/entrepreneur` every 6h for `alternative to` leads.
- `google-meta-winning-ads-spy.json` — Weekly extraction of 30d+ Google Ads and 14d+ Meta Ads winners.
- `competitor-churn-reviews-monitor.json` — Daily 1–3 star churn review extraction across Trustpilot & App Stores.
