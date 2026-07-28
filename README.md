# Elpris

Extract structured data from [elpris.dk](https://elpris.dk) — every electricity product Danish suppliers report to elpris.dk — supplier, price bands, and binding terms — across all 34 distribution areas. Optionally add the full all-in consumer price (øre/kWh) computed with elpris.dk's own formula.

**[Elpris on Apify →](https://apify.com/blackfalcondata/elpris-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🔌 product type, 👤 customer type, and more.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Stop after N listings (up to 20.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from elpris.dk on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from elpris.dk.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "zipCodes": [
    "2100"
  ],
  "includeCalculatedPrice": true,
  "maxResults": 50
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Optional free-text filter matched against supplier name and product name (case-insensitive substring). Leave empty to return all products. Paste a JSON array for multiple terms, e.g. ["andel","ewii"]. |
| `zipCodes` | array | `[]` | Restrict to the distribution area(s) covering these Danish zip codes (e.g. "2100", "8000"). Leave empty to cover all areas. |
| `gridAreas` | array | `[]` | Advanced: restrict to specific grid-area codes (e.g. "791" = Radius/Copenhagen, "344" = N1). Takes precedence over zip codes for area selection. |
| `productType` | enum | `"all"` | Filter by price model. |
| `customerType` | enum | `"all"` | Filter to products available for private or business customers. |
| `includePriceless` | boolean | `false` | Also include products that are currently listed without an active price band. |
| `includeCalculatedPrice` | boolean | `false` | Compute the full all-in consumer price (øre/kWh) — electricity + grid tariff + state taxes + Nord Pool spot — using elpris.dk's own calculation formula, so you get the comparable bottom-line number, not just the raw components. |
| `annualConsumptionKwh` | integer | `2000` | Consumption assumption for the price calculation. Default 2000 kWh matches elpris.dk's default (apartment ≤ 80 m²). |
| `includeVat` | boolean | `true` | Include 25% Danish VAT in the calculated price. |
| `maxResults` | integer | `0` | Maximum total records (0 = unlimited — the full market is ~9,000 product×area rows). |
| `compact` | boolean | `false` | Core fields only (for AI-agent / MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. |
| `incrementalMode` | boolean | `false` | Compare against previous run state and emit only NEW / UPDATED (e.g. price-changed) products. stateKey is optional — it defaults from your filter inputs so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked universe. Leave empty to auto-generate from filter inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip products whose content matches a product that expired in a prior run. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED products. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of products included in each notification message (1–20). |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token. Recipient must have messaged the business number within the last 24h. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "4531123456"). |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. For n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 51-field schema. Missing values are `null` — never omitted.

- `recordId`
- `productId`
- `productVariantId`
- `productName`
- `productType`
- `billingType`
- `description`
- `supplierName`
- `supplierCvr`
- `supplierType`
- `supplierHomepage`
- `supplierLogoUrl`
- `gridArea`
- `gridCompanyName`
- `priceZone`
- `forPrivate`
- `forBusiness`
- `binding`
- `bindingPeriod`
- `termination`
- `subscriptionBased`
- `priceUpdateInterval`
- `deliveryStart`
- `deliveryEnd`
- `deliveryPeriodDays`
- `paymentType`
- `numberOfPayments`
- `paymentMethods`
- `deposit`
- `fees`
- `otherFees`
- `introOffer`
- `firstTimeDiscount`
- `climateSustainableEnergyLevel`
- `productPrices`
- `commodityPriceOreKwh`
- `subscriptionKrMonth`
- `hasPrice`
- `calculatedTotalPriceOreKwh`
- `calculatedSupplierPriceOreKwh`
- `calculatedGridPriceOreKwh`
- `calculatedStatePriceOreKwh`
- `calculatedAnnualPriceDkk`
- `calculationConsumptionKwh`
- `calculationIncludesVat`
- `orderUrl`
- `readmoreUrl`
- `searchQuery`
- `source`
- `scrapedAt`
- `changeType`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "recordId": "b041c12783bdd0e73ef91cca46f0ecfac41190833a2b15fe891a5385992a8a0e",
  "productId": 186,
  "productVariantId": 0,
  "productName": "Inflytningstilbuddet",
  "productType": "Fast",
  "billingType": "flex",
  "description": null,
  "supplierName": "EnergidriftA/S",
  "supplierCvr": "43044281",
  "supplierType": "Elhandler",
  "supplierHomepage": "http://Energidrift.dk",
  "supplierLogoUrl": "https://elpris.dk/img/organisations/_110.png"
}
```

*Truncated — full records contain 51 fields. See Output fields for the complete schema.*

**[Try Elpris now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/elpris-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.05 |
| Product record | $0.002 |
| Calculated price | $0.004 |
| Incremental run | $0.5 |

See the [actor on Apify](https://apify.com/blackfalcondata/elpris-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape elpris.dk?**
Use this actor on Apify to extract structured data from elpris.dk. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get elpris.dk data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape elpris.dk?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check elpris.dk's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Elpris](https://apify.com/blackfalcondata/elpris-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
