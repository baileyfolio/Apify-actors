# PDF to Structured Data + OCR: Tables to JSON & CSV

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/baileyfolio/pdf-structured-ocr)

![Output preview](./preview.png)

Convert PDF files into clean, LLM-ready Markdown, structured tables (JSON and CSV), and per-page metadata. Pages with a real text layer are read directly; scanned or image-only pages are sent to Tesseract OCR automatically.

## What makes it different

- Tables come out as structured **JSON records and CSV**, not just text, including **borderless** and **multi-page** tables.
- **Per-page scanned-page detection** runs OCR only on pages that need it, so digital PDFs stay fast and accurate.
- Accepts direct PDF URLs or base64-encoded PDFs, with optional password for protected files.

## Quick start

1. Open the Actor on Apify: [https://apify.com/baileyfolio/pdf-structured-ocr](https://apify.com/baileyfolio/pdf-structured-ocr)
2. Set your input (example below) and click **Start**.
3. Download the results from the **Dataset** tab as JSON, CSV or Excel.

Example input:

```json
{
  "pdfUrls": [
    "https://www.irs.gov/pub/irs-pdf/fw9.pdf"
  ]
}
```

Run it from the API (replace YOUR_APIFY_TOKEN with your token):

```bash
curl -X POST "https://api.apify.com/v2/acts/VNodsgUjoYeIMdQyZ/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pdfUrls": ["https://www.irs.gov/pub/irs-pdf/fw9.pdf"]}'
```

### Main inputs

| Input | Type | Description |
| --- | --- | --- |
| `pdfUrls` | array | Direct links to PDF files |
| `pdfBase64Items` | array | Base64-encoded PDFs |
| `enableOcr` | boolean | Run OCR on pages without usable text (default true) |
| `forceOcr` | boolean | OCR every page |
| `extractTables` | boolean | Extract tables (default true) |
| `detectBorderlessTables` | boolean | Detect tables without ruling lines |
| `mergeMultiPageTables` | boolean | Merge tables that continue across pages |
| `maxPages` | integer | Limit pages per PDF (0 = all) |

## Sample output

Real output from verified run jKUZCQmDm6GbuBwrL (build 0.1.4, Dec 24, 2026). Full files: [sample-output.json](sample-output.json) · [sample-output.csv](sample-output.csv).

fw9.pdf (https://www.irs.gov/pub/irs-pdf/fw9.pdf): status succeeded, 6 pages, 4 tables, 0 pages needed OCR.

| Table | Pages | Strategy | Rows | Columns |
| --- | --- | --- | --- | --- |
| table-1 | 1 | ruled | 1 | 2 |
| table-2 | 1, 2 | borderless | 94 | 2 |
| table-3 | 3 | ruled | 5 | 2 |
| table-4 | 4, 5, 6 | borderless | 178 | 2 |

Extracted table-3 (page 3):

| IF the entity/individual on line 1 is a(n) . . . | THEN check the box for . . . |
| --- | --- |
| • Corporation | Corporation. |
| • Individual or • Sole proprietorship | Individual/sole proprietor. |
| • LLC classified as a partnership for U.S. federal tax purposes or • LLC that has filed F… | Limited liability company and enter the appropriate tax classification: P = Partnership,… |
| • Partnership | Partnership. |
| • Trust/estate | Trust/estate. |

sample-output.csv lists every extracted table cell (tableId, pages, strategy, row, column, cell).

## Links

- Apify Store: [https://apify.com/baileyfolio/pdf-structured-ocr](https://apify.com/baileyfolio/pdf-structured-ocr)
- More Actors by BaileyFolio: [apify.com/baileyfolio](https://apify.com/baileyfolio)
