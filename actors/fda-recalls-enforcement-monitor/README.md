# FDA Recall Monitor: Food, Drug & Device Recalls (openFDA)

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/baileyfolio/fda-recalls-enforcement-monitor)

![Output preview](./preview.png)

Track U.S. FDA food, drug and medical device recalls from the official, free openFDA enforcement API. Filter by category, recall class, status, keyword, firm, state and report date.

## What makes it different

- Queries **all 3 FDA recall categories (food, drug and medical device)** in a single run.
- With onlyNew, each scheduled run returns **only recalls not returned before**.
- Flat records with ISO dates and a link to each FDA recall event; optional openFDA API key for higher rate limits.

## Quick start

1. Open the Actor on Apify: [https://apify.com/baileyfolio/fda-recalls-enforcement-monitor](https://apify.com/baileyfolio/fda-recalls-enforcement-monitor)
2. Set your input (example below) and click **Start**.
3. Download the results from the **Dataset** tab as JSON, CSV or Excel.

Example input:

```json
{
  "categories": [
    "food",
    "drug",
    "device"
  ],
  "daysBack": 14,
  "maxItems": 150,
  "onlyNew": false
}
```

Run it from the API (replace YOUR_APIFY_TOKEN with your token):

```bash
curl -X POST "https://api.apify.com/v2/acts/AB6MQ5h1EkxPvrwdv/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"categories": ["food", "drug", "device"], "daysBack": 14, "maxItems": 150, "onlyNew": false}'
```

### Main inputs

| Input | Type | Description |
| --- | --- | --- |
| `categories` | array | food, drug, device (default all three) |
| `classification` | array | Class I, Class II, Class III |
| `status` | string | Ongoing, Completed, Terminated, Pending |
| `searchQuery` | string | Keywords in product, reason or firm |
| `recallingFirm` | string | Recalling firm name or part of it |
| `state` | string | Two-letter state of the recalling firm |
| `daysBack` | integer | Report-date lookback (default 30) |
| `maxItems` | integer | 1-1000 (default 100) |
| `onlyNew` | boolean | Skip recalls returned by earlier runs |

## Sample output

Real output from verified run YebBi1MMKGFbaOLuP (build 0.1.2, Dec 24, 2026). Full files: [sample-output.json](sample-output.json) · [sample-output.csv](sample-output.csv).

113 recalls returned. Showing 7 of them:

| category | classification | recall_number | recalling_firm | reason_for_recall | status | report_date |
| --- | --- | --- | --- | --- | --- | --- |
| food | Class I | H-0273-2027 | FRESHPOINT CENTRAL FLORIDA, INC. | Breakfast Sandwiches were produced using recalled bisc… | Ongoing | 2026-12-16 |
| food | Class I | H-0272-2027 | FRESHPOINT CENTRAL FLORIDA, INC. | Breakfast Sandwiches were produced using recalled bisc… | Ongoing | 2026-12-16 |
| food | Class I | H-0274-2027 | FRESHPOINT CENTRAL FLORIDA, INC. | Breakfast Sandwiches were produced using recalled bisc… | Ongoing | 2026-12-16 |
| drug | Class II | D-0225-2027 | EPM Packaging, Inc. | CGMP Deviations | Ongoing | 2026-12-16 |
| drug | Class II | D-0213-2027 | EPM Packaging, Inc. | CGMP Deviations | Ongoing | 2026-12-16 |
| device | Class II | Z-0635-2027 | Integra LifeSciences Corp. (NeuroSciences) | The devices do not meet the endotoxin limits required… | Ongoing | 2026-12-16 |
| device | Class II | Z-0642-2027 | IsoTis OrthoBiologics, Inc. | Plastic particulates may be present in bone putty. | Ongoing | 2026-12-16 |

## Automate it with n8n

A ready-to-import n8n workflow ([fda-recall-alerts-n8n.json](../../n8n-templates/fda-recall-alerts-n8n.json)) runs this Actor on a daily schedule, keeps only new results, and sends Slack and email alerts only when something new is found. Import it in n8n via Workflow menu > Import from File, then add your Apify token as a Header Auth credential.

## Links

- Apify Store: [https://apify.com/baileyfolio/fda-recalls-enforcement-monitor](https://apify.com/baileyfolio/fda-recalls-enforcement-monitor)
- More Actors by BaileyFolio: [apify.com/baileyfolio](https://apify.com/baileyfolio)
