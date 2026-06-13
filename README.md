# Maps Leadgen — n8n workflow for Yandex Maps + 2GIS scraping

A small n8n workflow that collects business contacts from Yandex Maps and 2GIS through Apify scrapers, deduplicates by phone number and geolocation, and returns a single XLSX file (three sheets: Yandex, 2GIS, Merged). Two trigger modes — direct webhook and call-from-bot.

## What it does

- Queries two Apify actors in parallel (`zen-studio~yandex-maps-scraper` and `zen-studio~2gis-places-scraper-api`)
- Tags every row with its source (`yandex` / `2gis`) and normalizes phone numbers to `+7XXXXXXXXXX`
- Deduplicates across both sources using a `phone + geohash(lat,lon, precision 4)` composite key
- Builds an XLSX binary with three sheets and returns it as a downloadable file
- Two entry points: a public webhook (for any HTTP caller) and an internal `executeWorkflow` trigger (for a Telegram bot wrapper)

## Stack

- **n8n** ≥ 1.50 (uses native nodes only: HTTP Request, Set, Code, Merge, Switch, Respond to Webhook)
- **Apify** — paid plan with the two listed actors enabled (free tier covers up to ~5–10K contacts/month depending on actor)
- **xlsx** — Node package, available in n8n's Code node sandbox by default

## Quick start

```bash
# 1. Import workflow.json into your n8n instance
#    UI: Workflows → Import from File → workflow.json

# 2. Create an Apify "HTTP Header Auth" credential in n8n:
#    Name: Apify Bearer
#    Header Name: Authorization
#    Header Value: Bearer <YOUR_APIFY_TOKEN>

# 3. Re-attach the credential to both Apify nodes (n8n prompts you on first open)

# 4. Activate the workflow

# 5. Test:
curl -X POST "https://<your-n8n>/webhook/<new-webhook-path>" \
  -H "Content-Type: application/json" \
  -d '{"query":"кофейни Москва","limit":50}'
```

The webhook returns an `.xlsx` file directly in the response body. Save it with `-o leads.xlsx`.

## Configuration

See [.env.example](./.env.example) for the Apify token format.

## Documentation

- [`docs/architecture.md`](./docs/architecture.md) — node-by-node breakdown of the workflow

## Canonical guide

Full walkthrough, screenshots, and the original case study — [delai.agency/avtomatizacii/leadgen-yandex-maps-2gis](https://delai.agency/avtomatizacii/leadgen-yandex-maps-2gis/).

## License

MIT — see [LICENSE](./LICENSE).
