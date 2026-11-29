# MISUMI USA BOM Formatter & Batch Part Pricing / Lead-Time Extractor

Stop checking MISUMI part numbers one by one. Clean messy Excel/CSV Bill of Materials (BOM) lists instantly and batch-extract live **USD unit pricing, shipping lead times (`daysToShip`), MOQ, stock status, and CAD availability** from MISUMI USA (`us.misumi-ec.com`).

---

## 🚀 Quick Links (Try Free — No Coding Required)

* **🛠️ Free Web BOM Formatter & Cleaner:** [https://misumi.faultcodewiki.com](https://misumi.faultcodewiki.com)
  * Paste messy spreadsheet columns, strip duplicates/whitespace, and generate a clean JSON/CSV array in 1 click.
* **⚡ Live Batch Price & Lead-Time Scraper (Apify Store):** [faultcodewiki/misumi-usa-scraper](https://apify.com/faultcodewiki/misumi-usa-scraper)
  * Export 100+ MISUMI part prices and lead times directly to **Excel (`.xlsx`), CSV, or JSON** in seconds.

---

## 💡 Why Engineers & Procurement Teams Use This

MISUMI USA does not offer an open, self-serve public API for quick anonymous BOM quoting without enterprise punchout/EDI onboarding. This toolkit acts as an instant **MISUMI USA API alternative**:

1. **Clean Your BOM:** Paste your raw part numbers into the [Free Web BOM Tool](https://misumi.faultcodewiki.com).
2. **Run Batch Extraction:** Drop the cleaned list into the [MISUMI USA Apify Actor](https://apify.com/faultcodewiki/misumi-usa-scraper) (includes $5.00/mo free Apify platform credits — test 300+ parts every month for $0.00).
3. **Download Excel/CSV:** Get a 1-level flat spreadsheet ready for ERP upload, vendor comparison, or BOM cost estimation.

---

## 📊 Sample Output Data (Excel / CSV / Flat JSON)

```json
{
  "querySource": "SFJ10-100",
  "partNumber": "SFJ10-100",
  "seriesCode": "110302634310",
  "productName": "Linear Shafts - Straight, Precision",
  "brand": "MISUMI",
  "category": "Linear Motion",
  "unitPriceUSD": 14.5,
  "currency": "USD",
  "daysToShip": 0,
  "inStock": true,
  "minOrderQty": 1,
  "cadAvailable": true,
  "specsSummary": "Shaft Dia. D(mm): 10 | Overall Length L(mm): 100 | Material: Equivalent to SUJ2",
  "url": "[https://us.misumi-ec.com/vona2/detail/110302634310/](https://us.misumi-ec.com/vona2/detail/110302634310/)"
}
