---
name: apify-b2b-ai-ecommerce-intelligence
description: Run 10 live B2B, AI RAG, Ad Spy, E-Commerce, and UAE Real Estate intelligence tools via Apify MCP or REST API (Multi-ATS jobs, DNS MX email validator, YouTube RAG chunker, Google/Meta Ads longevity spy, Reddit buyer-intent radar, Trustpilot/App Store churn monitor, Amazon revenue, eBay sold medians, UAE property deals).
---

# Apify B2B, AI RAG & E-Commerce Intelligence Skill

Use this skill whenever the user asks for live web intelligence across B2B hiring signals, verified company emails, YouTube transcripts for RAG, competitor Google/Meta ads, Reddit buyer-intent leads, competitor churn reviews, Amazon/eBay pricing, or Dubai/Abu Dhabi real estate deals.

## Quick Connect via MCP (`https://mcp.apify.com`)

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

## Tool Selection Guide

- **B2B Hiring Signals (5 ATS boards, no cookies):** `viktornovakuae/multi-ats-jobs-hiring-signals`
- **Corporate Emails + Live DNS MX Validation:** `viktornovakuae/b2b-contact-email-validator`
- **YouTube Transcripts -> 60s Semantic RAG Chunks:** `viktornovakuae/youtube-transcript-rag-chunker`
- **Google Ads 30d+/90d+ Evergreen Winners (Browserless RPC):** `viktornovakuae/google-ads-transparency-spy`
- **Meta Ad Library 14d+ Scaling Creatives:** `viktornovakuae/meta-ads-library-winner-hunter`
- **Reddit Buyer-Intent Leads (`alternative to`, `recommend`):** `viktornovakuae/reddit-buyer-intent-radar`
- **Trustpilot + App Store + Google Play 1-3★ Churn Reviews:** `viktornovakuae/unified-reviews-churn-monitor`
- **Dubai & Abu Dhabi Below-Market Property Deals (`AED/sqft`):** `viktornovakuae/uae-real-estate-deal-analyzer`
- **Amazon Monthly Sales & Revenue Estimator:** `viktornovakuae/amazon-product-revenue-intelligence`
- **eBay Sold Listings IQR Median Price Valuator:** `viktornovakuae/ebay-sold-price-valuator`

## REST API Fallback (`curl`)

```bash
curl -X POST "https://api.apify.com/v2/acts/viktornovakuae~google-ads-transparency-spy/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["shopify.com"], "countryCode": "US", "minActiveDays": 30}'
```
