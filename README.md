# Bank of Thailand Exchange Rates API — bank-of-thailand-exchange-rate

[![npm version](https://img.shields.io/npm/v/bank-of-thailand-exchange-rate.svg)](https://www.npmjs.com/package/bank-of-thailand-exchange-rate)
[![license](https://img.shields.io/npm/l/bank-of-thailand-exchange-rate.svg)](https://github.com/AllRates-Today/bank-of-thailand-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/bank-of-thailand-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/THB today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbot%3Fsource%3DUSD%26target%3DTHB&query=%24.rate&label=USD%2FTHB%20official%2C%20Bank%20of%20Thailand&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/bot/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbot%3Fsource%3DUSD%26target%3DTHB&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/bot/)

**Official Bank of Thailand (Thailand) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Bank of Thailand itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Bank of Thailand's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2002** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Bank of Thailand itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Bank of Thailand table](https://allratestoday.com/api/open/central-bank/bot/table.svg)](https://allratestoday.com/central-bank-rates-api/bot/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-30 by Bank of Thailand — 97 rates, first 60 shown. Updated 2026-12-30.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | THB | buy | 9.2069 |
| AED | THB | sell | 9.2931 |
| AUD | THB | buy | 21.7204 |
| AUD | THB | sell | 22.4257 |
| BDT | THB | buy | 0.2702 |
| BDT | THB | sell | 0.2727 |
| BHD | THB | buy | 89.6714 |
| BHD | THB | sell | 90.5107 |
| BND | THB | buy | 25.7483 |
| BND | THB | sell | 26.4977 |
| CAD | THB | buy | 23.4568 |
| CAD | THB | sell | 23.8083 |
| CHF | THB | buy | 38.9036 |
| CHF | THB | sell | 39.4087 |
| CNY | THB | buy | 5.0516 |
| CNY | THB | sell | 5.139 |
| CZK | THB | buy | 1.4668 |
| CZK | THB | sell | 1.4805 |
| DKK | THB | buy | 4.7988 |
| DKK | THB | sell | 4.8629 |
| EGP | THB | buy | 0.6287 |
| EGP | THB | sell | 0.6345 |
| EUR | THB | buy | 35.8168 |
| EUR | THB | sell | 36.4255 |
| GBP | THB | buy | 42.9372 |
| GBP | THB | sell | 43.7022 |
| HKD | THB | buy | 4.3041 |
| HKD | THB | sell | 4.3653 |
| HUF | THB | buy | 0.0986 |
| HUF | THB | sell | 0.0995 |
| IDR | THB | buy | 0.0017522 |
| IDR | THB | sell | 0.0019319 |
| ILS | THB | buy | 10.1979 |
| ILS | THB | sell | 10.2933 |
| INR | THB | buy | 0.3393 |
| INR | THB | sell | 0.3905 |
| IQD | THB | buy | 0.0223 |
| IQD | THB | sell | 0.0225 |
| JOD | THB | buy | 47.6941 |
| JOD | THB | sell | 48.1405 |
| JPY | THB | buy | 0.206371 |
| JPY | THB | sell | 0.212088 |
| KES | THB | buy | 0.2601 |
| KES | THB | sell | 0.2626 |
| KHR | THB | buy | 0.008284 |
| KHR | THB | sell | 0.008362 |
| KRW | THB | buy | 0.0254 |
| KRW | THB | sell | 0.0256 |
| KWD | THB | buy | 109.0106 |
| KWD | THB | sell | 110.0309 |
| LAK | THB | buy | 0.001495 |
| LAK | THB | sell | 0.001509 |
| LKR | THB | buy | 0.1012 |
| LKR | THB | sell | 0.1022 |
| MMK | THB | buy | 0.0161 |
| MMK | THB | sell | 0.0163 |
| MVR | THB | buy | 2.1873 |
| MVR | THB | sell | 2.2077 |
| MXN | THB | buy | 1.6998 |
| MXN | THB | sell | 1.7157 |

</details>

[Full table on the Bank of Thailand rates page](https://allratestoday.com/central-bank-rates-api/bot/) · Source: [Official rates published by BOT, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/bot/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install bank-of-thailand-exchange-rate
```

```bash
yarn add bank-of-thailand-exchange-rate
```

```bash
pnpm add bank-of-thailand-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/bank-of-thailand-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-thailand-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'bank-of-thailand-exchange-rate';

const pair = await getRate('USD', 'THB', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Bank of Thailand rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'THB', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'bot',
  name: 'Bank of Thailand',
  rate_date: '2026-11-11',   // Bank of Thailand's own publication date
  source: 'USD',
  target: 'THB',
  rate: 33.61,
  rate_type: 'reference',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'bank-of-thailand-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'bot',
  name: 'Bank of Thailand',
  rate_date: '2026-11-11',
  rates: [
    { "base": "USD", "quote": "THB", "type": "reference", "value": 33.61 },
    { "base": "USD", "quote": "THB", "type": "sell", "value": 33.7623 },
    { "base": "USD", "quote": "THB", "type": "buy", "value": 33.4414 },
    // … the rest of the official table (48 currencies vs THB)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 2002 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'bank-of-thailand-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'THB' });
```

**Response:**

```javascript
{
  bank: 'bot',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'bank-of-thailand-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'THB', from: '2026-01-01', to: '2026-11-11' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'bot',
  source: 'USD',
  target: 'THB',
  from: '2026-01-01',
  to: '2026-11-11',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-11', rate: 33.61, rate_type: 'reference', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Bank of Thailand currently publishes rates covering **48 currencies** against the THB (as of the latest table):

🇦🇪 `AED` · 🇦🇺 `AUD` · 🇧🇩 `BDT` · 🇧🇭 `BHD` · 🇧🇳 `BND` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇨🇿 `CZK` · 🇩🇰 `DKK` · 🇪🇬 `EGP` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇭🇰 `HKD` · 🇭🇺 `HUF` · 🇮🇩 `IDR` · 🇮🇱 `ILS` · 🇮🇳 `INR` · 🇮🇶 `IQD` · 🇯🇴 `JOD` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇭 `KHR` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇱🇦 `LAK` · 🇱🇰 `LKR` · 🇲🇲 `MMK` · 🇲🇻 `MVR` · 🇲🇽 `MXN` · 🇲🇾 `MYR` · 🇳🇴 `NOK` · 🇳🇵 `NPR` · 🇳🇿 `NZD` · 🇴🇲 `OMR` · 🇵🇬 `PGK` · 🇵🇭 `PHP` · 🇵🇰 `PKR` · 🇵🇱 `PLN` · 🇶🇦 `QAR` · 🇷🇺 `RUB` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇹🇼 `TWD` · 🇺🇸 `USD` · 🇻🇳 `VND` · 🇿🇦 `ZAR`

## 🏛️ Source

The Bank of Thailand releases a daily table combining the weighted-average interbank USD/THB rate — the canonical Thai reference — with average commercial-bank counter rates for 19 major currencies and market crossing rates for 29 more. It is published every Thai business day around 18:00 Bangkok time and is the series Thai accounting and customs practice cite.

- Publisher's own page: [Daily foreign exchange rates](https://www.bot.or.th/en/statistics/exchange-rate.html) · [www.bot.or.th/en/home.html](https://www.bot.or.th/en/home.html)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [Bank of Thailand rates page](https://allratestoday.com/central-bank-rates-api/bot/)
- In the API: usually by **11:25 UTC** (measured over the last 8 publications). Schedule a sync at or after that time and retry hourly until `rate_date` moves; every response carries the same figure as `available_by_utc` — see [when to poll](https://allratestoday.com/docs/#when-to-poll)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Bank of Thailand quotes **THB per 1 unit of foreign currency** (e.g. `base: "USD", quote: "THB"` means THB per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the central bank's series a row belongs to (`reference` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Bank of Thailand rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/bot/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('bot')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate bot ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Bank of Thailand does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via THB from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Bank of Thailand |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'bank-of-thailand-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('bank-of-thailand-exchange-rate');

getRate('USD', 'THB', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 2002 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/bot.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/bot/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Bank of Thailand rates page](https://allratestoday.com/central-bank-rates-api/bot/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/bank-of-thailand-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/bank-of-thailand-exchange-rate)

## 📜 License

MIT
