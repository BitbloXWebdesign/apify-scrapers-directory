# BitbloX Web Data, AI & Automation Scrapers (Apify Store)

Lightweight, proxy-friendly Apify Actors for **European E-Commerce, B2B Lead Generation, AI/GEO Readiness, Crypto Funding Arbitrage, Prediction Markets, and Sports APIs**.

All Actors are built in pure Node.js (zero headless browser overhead where possible), export cleanly to JSON/CSV/Excel, and are ready for **n8n, Make, Zapier, and Apify MCP**.

---

## AI, GEO & Developer Ecosystem

| Actor | What It Extracts | Pricing | Link |
| :--- | :--- | :--- | :--- |
| **llms.txt & AI-Ready Markdown Generator** | Crawls any site via `sitemap.xml` and outputs `llms.txt`, `llms-full.txt`, and RAG-ready Markdown | $2.00 / 1K pages | [Open on Apify](https://apify.com/bitblox/llms-txt-generator) |
| **AI & GEO Readiness Auditor** | Scores website discoverability for ChatGPT, Perplexity & Claude (`robots.txt`, `llms.txt`, Schema.org) | $4.00 / 1K domains | [Open on Apify](https://apify.com/bitblox/geo-readiness-auditor) |
| **Chrome Web Store Extensions & Developer Leads** | Extension users, ratings, developer emails, websites, `manifest_version` & permissions | $2.00 / 1K items | [Open on Apify](https://apify.com/bitblox/chrome-web-store-scraper) |
| **Shopify App Store Tracker** | App metadata, ratings, review counts, pricing plans, categories & Built for Shopify status | $2.50 / 1K apps | [Open on Apify](https://apify.com/bitblox/shopify-app-tracker) |

---

## European E-Commerce & Price Monitoring

| Actor | What It Extracts | Pricing | Link |
| :--- | :--- | :--- | :--- |
| **eMAG Scraper (Products, EAN & Seller Leads)** | eMAG.ro product prices, specs & verified B2B seller leads (CUI/VAT, email, phone, IBAN) | $2.50 / 1K items | [Open on Apify](https://apify.com/bitblox/emag-scraper) |
| **Tweakers Pricewatch Scraper (NL/BE)** | Lowest prices, bulk EAN/GTIN lookup, specs & all Dutch/Belgian webshop offers | $3.00 / 1K products | [Open on Apify](https://apify.com/bitblox/tweakers-pricewatch-scraper) |
| **Geizhals EU Scraper (DE/AT/EU/UK/PL)** | Product prices, bulk EAN lookup, specs & live merchant offers with shipping costs | $2.00 / 1K products | [Open on Apify](https://apify.com/bitblox/geizhals-eu-scraper) |
| **EU Refurbished Price & Grade Tracker** | Refurbed & Swappie SKU prices by storage, color & condition grade across 10 EU countries | $2.00 / 1K variants | [Open on Apify](https://apify.com/bitblox/eu-refurbished-tracker) |
| **Vinted EU Scraper** | Listings, prices, sizes, conditions & seller ratings across NL, BE, DE, FR, ES, IT, UK & PL | $2.00 / 1K items | [Open on Apify](https://apify.com/bitblox/vinted-eu-scraper) |
| **Cardmarket & TCGplayer Price Enricher** | MTG & Pokemon card lists enriched with live EUR/USD prices & arbitrage spreads | $2.00 / 1K cards | [Open on Apify](https://apify.com/bitblox/tcg-price-enricher) |
| **Warhammer 40k & AoS Stock & Price Tracker** | Live stock status, prices & MSRP discounts across EU/UK/US retailers | $2.00 / 1K items | [Open on Apify](https://apify.com/bitblox/warhammer-stock-price-tracker) |
| **NL Occasions + RDW Open Data Enrichment** | Dutch used cars enriched with official RDW APK expiry, import status & catalog price | $2.50 / 1K cars | [Open on Apify](https://apify.com/bitblox/nl-occasions-rdw) |

---

## B2B Lead Generation, Hiring Intent & Tenders

| Actor | What It Extracts | Pricing | Link |
| :--- | :--- | :--- | :--- |
| **Benelux Webshop Leads (NL/BE)** | Certified WebwinkelKeur & Thuiswinkel webshops with KvK, VAT, email & live tech stack | $3.00 / 1K leads | [Open on Apify](https://apify.com/bitblox/benelux-webshop-leads) |
| **European ATS Jobs API** | Live jobs & hiring intent from Recruitee, Personio, Teamtailor & Homerun career sites | $1.50 / 1K jobs | [Open on Apify](https://apify.com/bitblox/eu-ats-jobs-scraper) |
| **German B2B Lead & Impressum Enricher** | 11880.com business leads enriched with official German Impressum emails & contacts | $4.00 / 1K leads | [Open on Apify](https://apify.com/bitblox/dach-b2b-leads) |
| **EU Public Tenders Scraper (TED.europa.eu)** | European public procurement notices filtered by country, CPV code & keywords | $3.00 / 1K tenders | [Open on Apify](https://apify.com/bitblox/ted-eu-tenders) |
| **Immoweb Belgium Real Estate & Agencies** | Belgian property listings with agency phone numbers, emails & websites | $2.50 / 1K listings | [Open on Apify](https://apify.com/bitblox/immoweb-belgium-real-estate-agency-scraper) |

---

## Crypto Arbitrage, Prediction Markets & Sports API

| Actor | What It Extracts | Pricing | Link |
| :--- | :--- | :--- | :--- |
| **Crypto Funding Rate Arbitrage Scanner** | Perpetual funding rates & delta-neutral APY % across Hyperliquid, Bybit, dYdX & Gate.io | $2.00 / 1K pairs | [Open on Apify](https://apify.com/bitblox/crypto-funding-arbitrage) |
| **Polymarket & Kalshi Arbitrage Scanner** | Matched prediction market odds, YES/NO spreads & hedged arbitrage edges | $2.50 / 1K markets | [Open on Apify](https://apify.com/bitblox/polymarket-kalshi-arbitrage) |
| **ESPN Sports API (Scores, Odds, Injuries & Standings)** | Live scores, betting spreads, player injury reports (NBA/NFL/NHL/MLB) & standings for 11 leagues | $1.50 / 1K items | [Open on Apify](https://apify.com/bitblox/espn-sports-api) |

---

Built by [BitbloX](https://bitblox.nl/tools/).

---

## Ready-to-Import n8n Workflow Templates

Download pre-built n8n `.json` workflows for all 20 Actors in [`/n8n-templates/`](./n8n-templates/README.md).


## Make.com Blueprints (`make-blueprints/`)

Every Actor also has a ready-to-import **Make.com Scenario Blueprint** in [`make-blueprints/`](./make-blueprints):

1. Open **Make.com** -> Create a new Scenario.
2. Click the bottom-bar **... -> Import Blueprint** and select any `.json` file from `make-blueprints/`.
3. Replace `YOUR_APIFY_TOKEN` in the HTTP module URL with your Apify API token and connect Google Sheets, Slack, Telegram, or OpenAI.
