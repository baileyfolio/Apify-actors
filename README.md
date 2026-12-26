# BaileyFolio Apify Actors

Public showcase kits for BaileyFolio's five Apify Actors: [apify.com/baileyfolio](https://apify.com/baileyfolio).

Each Actor folder includes a README, sample JSON and CSV output, and a preview image. Ready-to-import n8n workflows are in [`n8n-templates/`](n8n-templates/).

## Actors

| Actor | Apify Store | Showcase | n8n template |
| --- | --- | --- | --- |
| PDF to Structured Data + OCR | [pdf-structured-ocr](https://apify.com/baileyfolio/pdf-structured-ocr) | [actors/pdf-structured-ocr/](actors/pdf-structured-ocr/) | — |
| SAM.gov Contract Opportunity Monitor | [sam-gov-contract-opportunity-monitor](https://apify.com/baileyfolio/sam-gov-contract-opportunity-monitor) | [actors/sam-gov-contract-opportunity-monitor/](actors/sam-gov-contract-opportunity-monitor/) | [sam-gov-daily-alerts-n8n.json](n8n-templates/sam-gov-daily-alerts-n8n.json) |
| USASpending.gov Recompete Monitor | [usaspending-contract-recompete-monitor](https://apify.com/baileyfolio/usaspending-contract-recompete-monitor) | [actors/usaspending-contract-recompete-monitor/](actors/usaspending-contract-recompete-monitor/) | [usaspending-recompete-tracker-n8n.json](n8n-templates/usaspending-recompete-tracker-n8n.json) |
| FDA Recall Monitor | [fda-recalls-enforcement-monitor](https://apify.com/baileyfolio/fda-recalls-enforcement-monitor) | [actors/fda-recalls-enforcement-monitor/](actors/fda-recalls-enforcement-monitor/) | [fda-recall-alerts-n8n.json](n8n-templates/fda-recall-alerts-n8n.json) |
| Federal Register Rulemaking Monitor | [federal-register-rulemaking-monitor](https://apify.com/baileyfolio/federal-register-rulemaking-monitor) | [actors/federal-register-rulemaking-monitor/](actors/federal-register-rulemaking-monitor/) | — |

## Quick Start with n8n

1. In n8n, open the workflow menu and choose **Import from File**.
2. Select any JSON file from [`n8n-templates/`](n8n-templates/).
3. Create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_API_TOKEN>`
4. Open the Apify HTTP request node in the imported workflow and attach that credential.
5. Optionally connect Slack and email alert nodes, then run the workflow.

Get an API token from the [Apify Console](https://console.apify.com/settings/integrations). The token stays in n8n credentials and is not stored in the workflow JSON.
