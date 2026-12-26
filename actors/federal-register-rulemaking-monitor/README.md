# Federal Register Monitor: Significant Rules & Open Comments

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/baileyfolio/federal-register-rulemaking-monitor)

![Output preview](./preview.png)

Track new final rules, proposed rules, notices and presidential documents published in the Federal Register, using the official, free Federal Register API (v1). No API key required.

## What makes it different

- Built-in filters for **significant rules** (significantOnly) and **open comment periods** (openForCommentOnly).
- Comment closing dates and comment URLs are included in every record.
- onlyNew makes scheduled runs return only documents not returned before.

## Quick start

1. Open the Actor on Apify: [https://apify.com/baileyfolio/federal-register-rulemaking-monitor](https://apify.com/baileyfolio/federal-register-rulemaking-monitor)
2. Set your input (example below) and click **Start**.
3. Download the results from the **Dataset** tab as JSON, CSV or Excel.

Example input:

```json
{
  "documentTypes": [
    "RULE",
    "PRORULE"
  ],
  "daysBack": 30,
  "maxItems": 10,
  "onlyNew": false
}
```

Run it from the API (replace YOUR_APIFY_TOKEN with your token):

```bash
curl -X POST "https://api.apify.com/v2/acts/braKW7mwAaoASPgkF/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"documentTypes": ["RULE", "PRORULE"], "daysBack": 30, "maxItems": 10, "onlyNew": false}'
```

### Main inputs

| Input | Type | Description |
| --- | --- | --- |
| `searchTerm` | string | Full-text search term |
| `documentTypes` | array | RULE, PRORULE, NOTICE, PRESDOCU |
| `agencies` | array | Agency slugs |
| `significantOnly` | boolean | Only significant rules |
| `openForCommentOnly` | boolean | Only documents with an open comment period |
| `daysBack` | integer | Publication lookback (default 14) |
| `maxItems` | integer | Maximum items (default 100) |
| `onlyNew` | boolean | Only documents not returned by earlier runs |

## Sample output

Real output from verified run YKeJdpd5LhEzTzH1u (build 0.1.2, Dec 24, 2026). Full files: [sample-output.json](sample-output.json) · [sample-output.csv](sample-output.csv).

| type | title | agencies | publication_date | comments_close_on |
| --- | --- | --- | --- | --- |
| Rule | Airworthiness Directives; ATR-GIE Avions de Transport… | Transportation Department, Federal Aviation Administra… | 2026-12-23 | — |
| Rule | Airworthiness Directives; Bombardier, Inc. Airplanes | Transportation Department, Federal Aviation Administra… | 2026-12-23 | — |
| Proposed Rule | Reconsideration of Reclassification of Areas in Illino… | Environmental Protection Agency | 2026-12-23 | 2027-01-22 |
| Rule | Medical Devices; General and Plastic Surgery Devices;… | Health and Human Services Department, Food and Drug Ad… | 2026-12-23 | — |
| Proposed Rule | Air Plan Approval; Pennsylvania; Revisions to Alleghen… | Environmental Protection Agency | 2026-12-23 | 2027-01-22 |
| Proposed Rule | Air Quality State Implementation Plan Approval; Arizon… | Environmental Protection Agency | 2026-12-23 | 2027-01-22 |

## Links

- Apify Store: [https://apify.com/baileyfolio/federal-register-rulemaking-monitor](https://apify.com/baileyfolio/federal-register-rulemaking-monitor)
- More Actors by BaileyFolio: [apify.com/baileyfolio](https://apify.com/baileyfolio)
