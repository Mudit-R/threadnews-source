# ThreadNews

**[Build a free topic brief](https://threadnews.online/brief?via=github)** · [Compare reporting](https://threadnews.online/?via=github) · [Subscribe to the free RSS feed](https://threadnews.online/feed.xml)

Researching a company, a market or a policy change? Search a phrase like *interest rates*, filter by publisher and select the reporting you want to keep. Download a Markdown reading list with headlines, dates and links for your next memo, class or newsletter. The recent edition is free and works without an account.

[Supporter membership](https://threadnews.online/pricing?via=github) extends search to up to 120 days of coverage and tracks unread updates on followed stories. Plans renew at **US$2 monthly or US$20 yearly** through PayPal until cancelled. Publisher paywalls still apply.

## Explore the live product

[Live site](https://threadnews.online) · [Ask ThreadNews](https://threadnews.online/ask) · [Timelines](https://threadnews.online/threads) · [G20 economy](https://threadnews.online/economy)

ThreadNews turns a live news feed into a source-linked research tool. It collects current reporting, follows selected events across years, and charts official G20 economic series. Ask ThreadNews connects those records so readers can check the evidence behind an answer.

~~~mermaid
flowchart LR
  Feeds[RSS and official releases] --> Worker[Cloudflare Worker]
  Worker --> D1[(Cloudflare D1)]
  Reader --> Worker
  D1 --> Retrieval[Rank public evidence]
  Retrieval --> Model[Gemini or Workers AI]
  Model --> Claims[Validate citation IDs]
  Claims --> Reader
~~~

Open a recent article and check **Compare coverage** for similar reporting, shared headline terms, and original source links. The feature uses a lazy-loaded React and TypeScript panel, an indexed D1 query, and a Python-trained headline matcher. [Implementation and reproducible benchmark](docs/COVERAGE_COMPARISON.md).

## Architecture

- **News ingestion.** Scheduled jobs collect metadata from publishers and public agencies. Stable identities, content hashes and source lineage preserve stronger evidence during refreshes.
- **Timelines.** Reviewed milestones distinguish event dates from publication dates. Public evidence retrieval shares the timeline preview rules.
- **Economic data.** Annual GDP and CPI, monthly CPI and quarterly CPI retain their separate definitions, reporting periods and sources.
- **AI answers.** The Worker retrieves a bounded set of public records, asks the model to cite those records by ID, validates the response and attaches links from the database. Readers can open the evidence directly when the model cannot answer.
- **Limits.** Request throttling and a daily inference budget bound the cost of a public feature. Source records and model responses can have gaps. Source cards make those gaps visible.

The homepage daily brief summarizes a rolling 24-hour edition. D1 stores the current brief and coordinates regeneration across concurrent requests. Each summary links back to its public source records.

Timeline catch-up compares a reader-selected window against the prior reviewed milestone. The Worker returns reviewed developments and linked reporting with their own date types, applies the public access rules before inference, and drops claims with unsupported numbers or baseline-only evidence.

Explore the [NVIDIA and Jensen Huang timeline](https://threadnews.online/threads/nvidia-jensen-huang) for a long-form example. Chapter navigation is generated from the visible milestones. The public repository includes the timeline preview and its licensed photograph.

Article pages show a source-backed summary by default, with a generated version loaded automatically when available. D1 stores the result against the evidence fingerprint, coordinates concurrent requests, and removes the cache when the corresponding article expires. Headline-only summaries are explicitly labelled.

## Run locally

Install Node.js 24. Seed the local D1 database with published timeline previews and an economic snapshot.

~~~sh
npm ci --prefix backend
npm --prefix backend run db:local
npm --prefix backend run db:demo
npm run dev
~~~

Open the URL printed by Wrangler. For Gemini inference, create backend/.dev.vars and set GEMINI_API_KEY there. Wrangler keeps this file local. To deploy with your own Cloudflare account, replace the example D1 UUID and add the Gemini key as a Worker secret.

~~~sh
npm test
npm run build
~~~

## Source release

Based on production revision 1c413ff10e205504aaab24c950e61b0b7b1f9e6a. This repository contains the site, Worker, migrations, tests and published sample data. Private deployment workflows and the full editorial archive live in the production repository.

Photos and source records retain their respective credits and rights. See [image credits](https://threadnews.online/about) for attribution.
