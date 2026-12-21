# MISUMI USA BOM Formatter & Batch Part Pricing / Lead-Time Extractor

Stop checking MISUMI part numbers one by one. Clean messy Excel/ERP Bill of Materials (BOM) lists instantly and batch-extract live **USD unit pricing, shipping lead times (`daysToShip`), MOQ, stock status, structured specs, and 2D/3D CAD availability** from MISUMI USA (`us.misumi-ec.com`).

---

## Quick Links (Try Free — No Coding Required)

- **Free Web BOM Formatter & Cleaner:** [https://bom.faultcodewiki.com](https://bom.faultcodewiki.com)
  - Paste messy spreadsheet columns, strip duplicate SKUs and header rows, and generate a ready-to-run JSON input payload in 1 click.
- **Live Batch Price & Lead-Time Scraper (Apify Store):** [faultcodewiki/misumi-usa-scraper](https://apify.com/faultcodewiki/misumi-usa-scraper)
  - Batch-quote up to **5,000 MISUMI parts per run** (~1–2 minutes per 100 SKUs via hybrid direct batch API + on-demand browser fallback) and export directly to **Excel (`.xlsx`), CSV, or JSON**.

---

## Why Engineers & Procurement Teams Use This

MISUMI USA does not offer an open, self-serve public API for instant BOM quoting without enterprise punchout/EDI onboarding. This toolkit acts as a ready-to-use **MISUMI USA API alternative**:

1. **Messy ERP & Excel BOM Paste Ready:** Automatically handles brand prefixes (e.g., `MISUMI SFJ6-50`, `NSK 608ZZ`), inline quantity notes (e.g., `SFJ6-100 (QTY 4)`), and case-sensitive ISO shaft tolerances (`SFJ10-100-h7`) while preserving your exact input string in `querySource` for instant Excel `VLOOKUP` matching.
2. **Predictable Pay-Per-Result Pricing ($0 on Unmatched SKUs):** Priced from **$19.00 / 1,000 saved results** on Apify Store (volume discounts apply on paid Apify plans). Invalid, discontinued, or unmatched part numbers are excluded before saving and cost **$0**. Standard Apify accounts include **$5.00/mo in free platform credits** (~260 priced parts every month at $0.00).
3. **Procurement-Safe Quoting:** Orderable configured SKUs return live USD unit prices and lead times, while items flagged by MISUMI USA as quote-required or unconfirmed lead time return `unitPriceUSD: null` to help avoid BOM quoting mistakes (with a 1:1 per-query diagnostic breakdown saved in `RUN_SUMMARY`).

---

## Sample Output Data (Excel / CSV / Flat JSON)

```json
{
  "querySource": "MISUMI SFJ10-100",
  "partNumber": "SFJ10-100",
  "seriesCode": "110302634310",
  "productName": "Linear Shaft - Straight, Precision",
  "brand": "MISUMI",
  "category": "Linear Shafts",
  "unitPriceUSD": 4.84,
  "currency": "USD",
  "daysToShip": 1,
  "inStock": true,
  "minOrderQty": 1,
  "cadAvailable": true,
  "specsSummary": "Shaft Diameter D(mm): 10 | Tolerance: g6 | Length L(mm): 100 | Material: 52100 Bearing Steel Equivalent",
  "imageUrl": "[https://us.misumi-ec.com/linked/material/mech/MSM1/PHOTO/10302634310.jpg](https://us.misumi-ec.com/linked/material/mech/MSM1/PHOTO/10302634310.jpg)",
  "url": "[https://us.misumi-ec.com/vona2/detail/110302634310/?HissuCode=SFJ10-100&PNSearch=SFJ10-100&seriesCode=110302634310](https://us.misumi-ec.com/vona2/detail/110302634310/?HissuCode=SFJ10-100&PNSearch=SFJ10-100&seriesCode=110302634310)",
  "scrapedAt": "2026-12-21T08:29:03Z"
}
```

---

## Quick Python API Example

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

run = client.actor("faultcodewiki/misumi-usa-scraper").call(
    run_input={
        "partNumbers": ["SFJ10-100", "NSK 608ZZ", "HFS5-2020-300", "LHFRW12"],
        "startUrls": [],
        "maxItems": 25,
        "proxyConfiguration": {"useApifyProxy": True},
    }
)

for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"{row['querySource']} -> {row['partNumber']} | ${row['unitPriceUSD']} | {row['daysToShip']}d")
```

---

*Independent B2B Engineering Tool by Industrial Data Labs · Not affiliated with MISUMI Corporation.*
