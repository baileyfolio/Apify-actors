# USASpending.gov Recompete, Awards & Subawards Monitor

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/baileyfolio/usaspending-contract-recompete-monitor)

![Output preview](./preview.png)

Track federal contract awards, contract subawards, and upcoming recompetes (prime contracts whose period of performance is ending soon) using the official, free USASpending.gov API. No API key required.

## What makes it different

- **Recompetes, awards and subawards in one Actor** via the mode input.
- Recompetes are sorted by end date (soonest first) and include daysUntilExpiration.
- onlyNew (default true) makes scheduled runs return only awards not seen before.

## Quick start

1. Open the Actor on Apify: [https://apify.com/baileyfolio/usaspending-contract-recompete-monitor](https://apify.com/baileyfolio/usaspending-contract-recompete-monitor)
2. Set your input (example below) and click **Start**.
3. Download the results from the **Dataset** tab as JSON, CSV or Excel.

Example input:

```json
{
  "mode": "recompetes",
  "naicsCodes": [
    "541511"
  ],
  "expiringWithinDays": 180,
  "maxRecords": 10,
  "onlyNew": false
}
```

Run it from the API (replace YOUR_APIFY_TOKEN with your token):

```bash
curl -X POST "https://api.apify.com/v2/acts/4W5a69W5Qfh8jpCsy/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "recompetes", "naicsCodes": ["541511"], "expiringWithinDays": 180, "maxRecords": 10, "onlyNew": false}'
```

### Main inputs

| Input | Type | Description |
| --- | --- | --- |
| `mode` | string | awards, subawards or recompetes |
| `naicsCodes` | array | NAICS codes, 2-6 digits; prefixes allowed |
| `pscCodes` | array | PSC codes; prefixes allowed |
| `awardingAgency` | string | Top-tier or sub-tier agency name |
| `recipientName` | string | Recipient / sub-awardee name, UEI or DUNS |
| `stateCode` | string | Place-of-performance state, e.g. FL |
| `keywords` | array | Keywords searched by USASpending.gov |
| `minAwardAmount` | number | Minimum award amount (USD) |
| `expiringWithinDays` | integer | Recompete window in days, 1-730 (default 180) |
| `maxRecords` | integer | 1-5000 (default 100) |
| `onlyNew` | boolean | Skip awards returned by earlier runs (default true) |

## Sample output

Real output from verified run MWQOp09ZOHbiMarf2 (build 0.1.2, Dec 24, 2026). Full files: [sample-output.json](sample-output.json) · [sample-output.csv](sample-output.csv).

| awardId | recipientName | awardAmount | awardingAgency | endDate | daysUntilExpiration |
| --- | --- | --- | --- | --- | --- |
| FA855326FB006 | HONEYWELL INTERNATIONAL INC. | $89,130 | Department of Defense | 2026-12-24 | 0 |
| FA489026F0086 | RHOMBUS POWER INC | $550,000 | Department of Defense | 2026-12-25 | 1 |
| FA945325FX019 | KBR WYLE SERVICES, LLC | $1,765,306 | Department of Defense | 2026-12-25 | 1 |
| 140D0426F0095 | BOOZ ALLEN HAMILTON INC | $1,881,826 | Department of the Interior | 2026-12-26 | 2 |
| 36C24926N0275 | CLINICOMP INTERNATIONAL INC | $1,550,748 | Department of Veterans Affairs | 2026-12-26 | 2 |
| 47QFEA25F0005 | BOOZ ALLEN HAMILTON INC | $23,419,255 | General Services Administration | 2026-12-26 | 2 |

## Automate it with n8n

A ready-to-import n8n workflow ([usaspending-recompete-tracker-n8n.json](../../n8n-templates/usaspending-recompete-tracker-n8n.json)) runs this Actor on a daily schedule, keeps only new results, and sends Slack and email alerts only when something new is found. Import it in n8n via Workflow menu > Import from File, then add your Apify token as a Header Auth credential.

## Links

- Apify Store: [https://apify.com/baileyfolio/usaspending-contract-recompete-monitor](https://apify.com/baileyfolio/usaspending-contract-recompete-monitor)
- More Actors by BaileyFolio: [apify.com/baileyfolio](https://apify.com/baileyfolio)
