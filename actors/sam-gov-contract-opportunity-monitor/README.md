# SAM.gov Contract Opportunity Monitor: Daily CSV, No API Key

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/baileyfolio/sam-gov-contract-opportunity-monitor)

![Output preview](./preview.png)

Monitor SAM.gov federal contract opportunities using the official, free, public daily Contract Opportunities CSV extract. No SAM.gov API key is required and no HTML pages are scraped.

## What makes it different

- Reads the **official SAM.gov daily CSV extract** instead of scraping pages, so it needs **no API key** and avoids HTML breakage.
- Turn on onlyNew for **only-new delta alerts**: each scheduled run returns only opportunities not returned before.
- Filters by NAICS, PSC, set-aside (Small Business, 8(a), WOSB, SDVOSB, HUBZone), state, keywords, notice type and days until deadline.

## Quick start

1. Open the Actor on Apify: [https://apify.com/baileyfolio/sam-gov-contract-opportunity-monitor](https://apify.com/baileyfolio/sam-gov-contract-opportunity-monitor)
2. Set your input (example below) and click **Start**.
3. Download the results from the **Dataset** tab as JSON, CSV or Excel.

Example input:

```json
{
  "naicsCodes": [
    "541511"
  ],
  "onlyActive": true,
  "onlyNew": false,
  "markSeen": false,
  "maxRecords": 10
}
```

Run it from the API (replace YOUR_APIFY_TOKEN with your token):

```bash
curl -X POST "https://api.apify.com/v2/acts/slugthz3bfztsiO3A/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"naicsCodes": ["541511"], "onlyActive": true, "onlyNew": false, "markSeen": false, "maxRecords": 10}'
```

### Main inputs

| Input | Type | Description |
| --- | --- | --- |
| `naicsCodes` | array | NAICS codes, exact or prefix (e.g. 541511, 5415) |
| `pscCodes` | array | PSC codes, exact or prefix |
| `setAsideTypes` | array | Set-aside groups, codes or names |
| `states` | array | Place-of-performance state codes |
| `minDaysUntilDeadline` | integer | Skip notices closing sooner than N days |
| `includeKeywords` | array | Keep if any keyword matches |
| `excludeKeywords` | array | Drop if any keyword matches |
| `noticeTypes` | array | Exact notice types to keep |
| `onlyActive` | boolean | Keep only active notices (default true) |
| `onlyNew` | boolean | Only notices not returned by earlier runs |
| `maxRecords` | integer | Cap on returned records |

## Sample output

Real output from verified run scUn1EdqKkNRuxgNG (build 0.1.3, Dec 24, 2026). Full files: [sample-output.json](sample-output.json) · [sample-output.csv](sample-output.csv).

| title | type | subTier | naicsCode | responseDeadline | daysUntilDeadline |
| --- | --- | --- | --- | --- | --- |
| D--Satellite Shoreline Processing System | Award Notice | US GEOLOGICAL SURVEY | 541511 | — | — |
| D--Leavenworth SWISP Programming | Award Notice | DEPARTMENTAL OFFICES | 541511 | — | — |
| DA10--Jan 10 Prudentia Medcodr (VA-27-00008697) | Combined Synopsis/Solicitation | VETERANS AFFAIRS, DEPARTMENT OF | 541511 | 2026-12-31 | 7 |
| DA10--Jan 10 Prudentia Medcodr (VA-27-00008697) | Combined Synopsis/Solicitation | VETERANS AFFAIRS, DEPARTMENT OF | 541511 | 2026-12-31 | 7 |
| 7A--EO 14398: IN SUPPORT OF USGS, GMEG SCIENCE CENTER | Award Notice | DEPARTMENTAL OFFICES | 541511 | — | — |
| INL Bogota DIRAN CASOB Software upgrades | Sources Sought | STATE, DEPARTMENT OF | 541511 | 2026-12-29 | 5 |

## Automate it with n8n

A ready-to-import n8n workflow ([sam-gov-daily-alerts-n8n.json](../../n8n-templates/sam-gov-daily-alerts-n8n.json)) runs this Actor on a daily schedule, keeps only new results, and sends Slack and email alerts only when something new is found. Import it in n8n via Workflow menu > Import from File, then add your Apify token as a Header Auth credential.

## Links

- Apify Store: [https://apify.com/baileyfolio/sam-gov-contract-opportunity-monitor](https://apify.com/baileyfolio/sam-gov-contract-opportunity-monitor)
- More Actors by BaileyFolio: [apify.com/baileyfolio](https://apify.com/baileyfolio)
