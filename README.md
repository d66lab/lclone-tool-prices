# Lclone AI Tools Pricing Dataset

A verified snapshot of AI voice/video cloning and related tools tracked by
[Lclone](https://www.lclone.com): category, starting price, free-tier
availability, official website, and the date each entry was last checked
against the vendor's official pages.

- **Snapshot date:** 2027-01-02
- **Latest file:** `lclone-tools-2027-01-02.csv`
- **Rows:** 353 tools
- **Source:** https://www.lclone.com (tool directory pages; each row's
  `source_url` points to the tool's page on Lclone)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) —
  free to use with attribution to Lclone (lclone.com).

## Columns

| Column | Meaning |
|---|---|
| `tool_name` | Tool name as listed on Lclone |
| `category` | Lclone category (e.g. 声音克隆 voice cloning, 数字人 digital human, GPU 云 GPU cloud) |
| `starting_price` | Lowest published paid-plan price as listed on the vendor's official pricing page, in the vendor's own currency/format (e.g. `$29/月起` = from $29/month). `unverified` when no price was confirmed |
| `has_free_tier` | `yes` / `no` / `unverified` — whether the vendor offers a free plan or free tier |
| `official_url` | Vendor's official website (plain homepage/product URL, no affiliate or tracking links) |
| `last_verified` | Date (YYYY-MM-DD) the entry was last checked against official sources |
| `source_url` | The tool's page on lclone.com |

## Verification method

- Prices and free-tier status are read from the vendor's official website /
  pricing page, not from third-party aggregators.
- Promotional, first-month, and limited-time prices are not recorded as the
  starting price; the regular published price is used.
- Fields that could not be confirmed from an official source are marked
  `unverified` rather than estimated or copied from other directories.
  In this snapshot, 151 of 353 starting prices (42.8%) and 27 of 353
  free-tier values (7.6%) are `unverified` — mostly tools whose pricing is
  usage-based, quote-only, or not published.
- `official_url` values are plain vendor URLs with no affiliate parameters.

## Freshness / expiry

- Every row carries its own `last_verified` date. Treat a row as **stale
  90 days after its `last_verified` date**: prices change, and a stale row
  should be re-checked against the vendor's pricing page before use.
- This snapshot's verification dates range from 2026-11-29 to 2026-12-31,
  so rows begin expiring from 2027-02-27.
- Lclone re-checks entries on a rolling basis and publishes updated
  snapshots when entries change; always prefer the newest snapshot and
  check `last_verified` per row. Older dated CSV files are kept as history.

## Attribution

If you use this dataset, please credit:

> Data: Lclone (https://www.lclone.com), CC BY 4.0.

## Notes

- Prices are public list prices at verification time; actual prices may
  differ by region, billing period, and promotions.
- Category names are in Chinese, matching the Lclone directory taxonomy.
