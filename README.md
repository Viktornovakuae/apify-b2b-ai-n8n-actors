# B2B, AI RAG, Ad Spy & E-Commerce MCP Toolkit (Apify + n8n + Make.com)

A production-ready suite of **10 browserless & structured Apify Actors**, **pre-configured Model Context Protocol (MCP) server tools** for Claude Desktop / Cursor / Windsurf, **6 n8n automation workflows**, and **3 Make.com (Integromat) blueprints**.

---

## 1. Connect All 10 Tools via MCP (`https://mcp.apify.com`)

Drop `mcp_config.json` into **Claude Desktop**, **Cursor**, **Windsurf**, or any MCP client to pre-load all 10 live intelligence tools via Apify's official `tools` parameter:

### Option A — Seamless OAuth (No Manual Token Needed)
```json
{
  "mcpServers": {
    "b2b-ai-ecommerce-intelligence": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=viktornovakuae/multi-ats-jobs-hiring-signals,viktornovakuae/b2b-contact-email-validator,viktornovakuae/youtube-transcript-rag-chunker,viktornovakuae/google-ads-transparency-spy,viktornovakuae/meta-ads-library-winner-hunter,viktornovakuae/reddit-buyer-intent-radar,viktornovakuae/unified-reviews-churn-monitor,viktornovakuae/uae-real-estate-deal-analyzer,viktornovakuae/amazon-product-revenue-intelligence,viktornovakuae/ebay-sold-price-valuator"
    }
  }
}
```

### Option B — Headless / CI Agents (Bearer API Token)
Add `"headers": { "Authorization": "Bearer YOUR_APIFY_API_TOKEN" }` (see [`mcp_config.json`](./mcp_config.json)).

---

## 2. Included Tools (`Pay-Per-Event`, Free Demo Built-In)

| Tool | What It Extracts & Enriches | Pricing | Link |
| :--- | :--- | :---: | :--- |
| **Multi-ATS Jobs & Hiring Signals** | Greenhouse, Lever, Ashby, Workable & SmartRecruiters jobs + salaries + B2B sales signals | `$2.20 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/multi-ats-jobs-hiring-signals?fpr=1q038u) |
| **B2B Contact + MX Email Validator** | 2-in-1 domain crawler (`/contact`, `/about`) + live DNS MX/SPF & disposable check | `$0.95 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/b2b-contact-email-validator?fpr=1q038u) |
| **Unified Reviews & Churn Monitor** | Trustpilot + Apple App Store + Google Play reviews with `HIGH_CHURN_RISK` tags | `$0.45 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/unified-reviews-churn-monitor?fpr=1q038u) |
| **YouTube Transcript & RAG Chunker** | 60s semantic Markdown paragraphs (`?t=Ns` links) + sponsor/affiliate URLs | `$0.65 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/youtube-transcript-rag-chunker?fpr=1q038u) |
| **Reddit Buyer-Intent Lead Radar** | 0–100 Buyer-Intent scoring (`alternative to`, `recommend`) with archive fallback | `$0.90 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/reddit-buyer-intent-radar?fpr=1q038u) |
| **eBay Sold Price Valuator** | IQR-trimmed median sold price, fair-value band & max flip buy price | `$1.80 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/ebay-sold-price-valuator?fpr=1q038u) |
| **Google Ads Transparency Spy** | Browserless Google Ads RPC ranked by active days (`90d+` evergreen winners) | `$1.20 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/google-ads-transparency-spy?fpr=1q038u) |
| **Meta Ad Library Winner Hunter** | FB & IG ads with Days Running, collation duplicates & funnel domain | `$0.55 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/meta-ads-library-winner-hunter?fpr=1q038u) |
| **UAE Real Estate Deal Analyzer** | Dubai, Abu Dhabi & RAK listings with `AED/sqft` vs cohort median & gross yield | `$1.20 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/uae-real-estate-deal-analyzer?fpr=1q038u) |
| **Amazon Revenue Intelligence** | 10 Amazon stores with Monthly Units Bought & Estimated Monthly Revenue | `$1.60 / 1k` | [Run on Apify](https://apify.com/viktornovakuae/amazon-product-revenue-intelligence?fpr=1q038u) |

---

## 3. Ready-to-Import n8n Workflows (`n8n-templates/`)

Import any `.json` file from [`n8n-templates/`](./n8n-templates) directly into n8n and replace `YOUR_APIFY_API_TOKEN`:
- `b2b-hiring-signals-to-verified-contacts.json` — Detect companies hiring Sales/GTM roles across 5 ATS boards and validate corporate emails via DNS MX.
- `uae-below-market-deal-radar.json` — Automated scan for below-market Dubai Marina & Abu Dhabi properties.
- `youtube-to-rag-markdown.json` — Turn YouTube videos into timestamped Markdown chunks for vector DBs.
- `reddit-buyer-intent-radar.json` — Monitor `r/SaaS` & `r/entrepreneur` every 6h for `alternative to` buyer-intent leads.
- `google-meta-winning-ads-spy.json` — Weekly extraction of 30d+ Google Ads and 14d+ Meta Ads winners.
- `competitor-churn-reviews-monitor.json` — Daily 1–3 star churn review extraction across Trustpilot, App Store & Google Play.

---

## 4. Ready-to-Import Make.com Blueprints (`make-blueprints/`)

In Make.com, open a new Scenario → click **`...` (More) → Import Blueprint**, select any `.json` from [`make-blueprints/`](./make-blueprints), and replace `YOUR_APIFY_API_TOKEN`:
- `make-b2b-ats-hiring-to-verified-emails.json` — Multi-ATS hiring signals → verified company contacts & MX validation.
- `make-google-meta-winning-ads-spy.json` — Competitor Google Ads (30d+) & Meta Ad Library (14d+) creative spy.
- `make-youtube-rag-transcript-chunker.json` — YouTube video URL → 60-second semantic RAG chunks.

---

## 5. Step-by-Step Guides & Architecture Deep Dives

1. [How to Build a Cookie-Free B2B Lead Pipeline: ATS Hiring Signals + Live DNS MX Email Validation](https://dev.to/viktornovakuae/how-to-build-a-cookie-free-b2b-lead-pipeline-ats-hiring-signals-live-dns-mx-email-validation-4da)
2. [Reverse-Engineering Winning Google & Meta Ads by Active Longevity Days (No Browser Needed for Google RPC)](https://dev.to/viktornovakuae/reverse-engineering-winning-google-meta-ads-by-active-longevity-days-no-browser-needed-for-19em)
3. [E-Commerce Market Intelligence: Estimating Amazon Revenue, eBay Resale Medians & Customer Churn](https://dev.to/viktornovakuae/e-commerce-market-intelligence-estimating-amazon-revenue-ebay-resale-medians-customer-churn-11ce)
4. [How to Feed Clean YouTube Transcripts & Live B2B Data into AI Agents (MCP + n8n + Apify)](https://dev.to/viktornovakuae/how-to-feed-clean-youtube-transcripts-live-b2b-data-into-ai-agents-mcp-n8n-apify-5662)
5. [How I Automated Dubai & Abu Dhabi Real Estate Deal Hunting with AED/sqft Cohort Benchmarking](https://dev.to/viktornovakuae/how-to-automated-dubai-abu-dhabi-real-estate-deal-hunting-with-aedsqft-cohort-benchmarking-n8n--5f7p)

### Featured Production n8n Templates (18–20 Nodes, AI + CRM Ready)
- [`n8n-templates/b2b-outbound-ai-engine.json`](n8n-templates/b2b-outbound-ai-engine.json) — Multi-ATS hiring signals -> DNS MX validation -> OpenAI personalized outreach -> Google Sheets, Slack & Gmail.
- [`n8n-templates/winning-ads-competitor-spy-ai-brief.json`](n8n-templates/winning-ads-competitor-spy-ai-brief.json) — Google Ads Transparency + Meta Ad Library longevity filter -> OpenAI creative angle teardown -> Google Sheets, Slack & Gmail.
- [`n8n-templates/youtube-rag-knowledge-base-engine.json`](n8n-templates/youtube-rag-knowledge-base-engine.json) — YouTube 60s semantic RAG chunker -> OpenAI insight extraction -> Google Sheets, Slack & Gmail.

> **New to Apify?** [Create a free Apify account ($5/mo free platform credits)](https://apify.com?fpr=1q038u) to run all 10 Actors via API, n8n, Make.com, or MCP.
