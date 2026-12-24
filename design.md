# HarvestIQ — Technical Design (Release 1.0)

**Client:** Sri Lakshmi Chilli Traders, Guntur  
**Project:** Dry Chilli Trading Analytics  
**Source:** LogicVeda BRD LV/DEL/BRD/2026-251, Version 1.0  
**Document status:** Draft for client approval  
**Version:** 0.1  
**Prepared by:** Archita Pawar
**Date prepared:** 24 December 2026

> This document records the proposed data flow, analytical tables, measures and validation checks for Release 1.0. It is not evidence of client approval. Keep build work beyond the first data slice paused until written client approval or written authorization to proceed is received.

## Data flow

1. **Input files:** Twelve monthly client ledger CSV exports for December 2025–November 2026 (4,350 rows as stated in the BRD), plus daily Agmarknet dry-chilli prices and arrivals for Guntur APMC from 1 December 2025 to the latest available date.
2. **Cleaning steps:** Preserve source files unchanged; load with file/row lineage; standardize transaction labels, dates, variety/grade/stalk labels and units using approved mappings; convert quantities to quintals and rates to ₹/quintal using the BRD rules; identify duplicates/test rows; validate and reconcile every row; quarantine exceptions with reasons; remove farmer names and mobile numbers from all outputs outside raw files.
3. **Output tables:** Purchases, sales, cold-storage lots and movements, sale-to-lot allocations, coded farmers/buyers, varieties, grades, calendar, daily public market prices, row-disposition/reconciliation results and data-source manifest.

## Proposed architecture

- **Python 3.11+** for ingestion, transformation orchestration and automated checks.
- **Pandas** for tabular cleaning and transformation.
- **Pandera** for column/schema validation and fail-fast checks.
- **Parquet** for curated columnar data storage.
- **DuckDB** for documented SQL models and analytical tables over Parquet.
- **Streamlit** for the partner-facing dashboard.
- **Docker** for a repeatable runtime and **GitHub Actions** for automated tests.

These are proposed selections within the BRD's required technology options; confirm them with the project team/mentor before treating them as final.

## Tables and grain

| Table | Grain | Purpose |
|---|---|---|
| `fact_purchases` | One accepted purchase transaction | Purchase quantity, normalized rate/value, coded farmer, variety, grade and dates |
| `fact_sales` | One accepted sale transaction | Sale quantity, normalized rate/value, coded buyer, variety and dates |
| `dim_storage_lot` | One cold-storage lot | Lot identity, variety, purchase linkage and status |
| `fact_storage_movements` | One lot movement | Bags in/out, balance and movement date where source data supports it |
| `bridge_sale_lot_allocation` | One sale-to-lot allocation | Supports explicit lot matching and FIFO fallback; records allocated quantity and method |
| `dim_party` | One coded party | Farmer/buyer codes only in analytical outputs |
| `dim_variety` / `dim_grade` | One canonical variety / grade | Approved source-label mappings |
| `dim_calendar` | One calendar date | Day, week, month and year attributes |
| `fact_market_daily` | One market × variety × date | Min/max/modal prices, arrivals, units and source lineage |
| `row_disposition` | One source row | Accepted, corrected or set aside, with reason |
| `data_source_manifest` | One source/download file | Source, download date, query details and checksum |

## Measures

All measures will be defined once in documented SQL or one governed calculation layer.

- **Purchase price per quintal:** normalize source rates using the BRD rule: a rate below ₹1,000 is per kg and is multiplied by 100; otherwise it is already per quintal.
- **Purchase vs market:** compare the normalized purchase rate with the applicable same-day Guntur benchmark for the same variety. The BRD specifies Best → maximum, Medium → modal, Tallu → minimum, and Stemless → applicable market price plus 8%. Other grade mappings and the variety 341 mapping require confirmation.
- **Sales gross margin:** sale price less the average buying price of the same variety in that month. Confirm whether the average is simple or quantity-weighted before implementation.
- **Payment/receipt duration:** purchase date to payment date, and sale date to receipt date. Confirm which source field represents receipt date.
- **Cold-storage lot result:** show buying value, holding duration, rent, estimated weight loss, interest, allocated sale value and net result. BRD rules state ₹180 per bag per season (up to nine months), 1% weight loss per month and 12% annual interest on buying value. Confirm the exact partial-month, compounding, rent-cap and partial-sale conventions before final calculations.
- **Purchase-date counterfactual:** compare the lot's actual storage outcome with the value/result from selling on the purchase date at the applicable yard benchmark. Confirm the precise cost and quantity basis with the client before publishing this measure.
- **Open-lot valuation:** latest valid matching yard price, with valuation date and any missing-data warning shown; this is a should-have requirement.

## Validation and checks

1. **File/schema:** all expected files present and readable; required columns and types checked on every run.
2. **Row accounting:** every source row is accepted as-is, accepted with a documented correction, or set aside with a reason; monthly and total counts reconcile to source files.
3. **Duplicates/test rows:** exact duplicates and test rows are listed and set aside as required by the BRD; do not silently delete likely/business-key duplicates.
4. **Domain and unit checks:** transaction type and mapping values are approved; quantities convert to quintals (1 bag = 40 kg); normalized rates follow the BRD threshold rule.
5. **Market data:** one row per market/variety/day at the selected grain; prices are positive; minimum ≤ modal ≤ maximum; prices are ₹/quintal; missing days are listed and never silently filled.
6. **Relational/lot checks:** valid dimension references; sale allocations do not exceed available lot stock; lot balances reconcile; explicit-lot and FIFO allocations are traceable.
7. **Measure checks:** unit tests for conversions and formulas; one storage lot independently calculated by hand and matched to the pipeline.
8. **Privacy checks:** farmer names and phone numbers do not appear in curated tables, reports, dashboards, logs, screenshots or repository.
9. **Reproducibility:** two clean-machine runs produce the same tables and reconciled row counts; automated tests run in CI.

A failed mandatory check stops the run with a clear, privacy-safe error message.

## Open decisions requiring client confirmation

- How to match storage records with a storage name but no lot code.
- Whether variety 341 maps to Guntur “Byadgi” or “Other”.
- Whether Tallu sold to masala companies is compared with market prices.
- Benchmark mappings for grades not explicitly covered in the BRD.
- Interest convention, partial-month handling, monthly weight-loss basis, rent cap and partial-lot sale allocation.
- Whether monthly average purchase price is simple or quantity-weighted.
- Which field represents sale receipt date.
- Market-name/commodity mapping and the policy for missing same-day prices.


## Approval and Build Gate

| Item | Status |
|---|---|
| Design document created | Done |
| Design document added to repository | Done |
| Sent to client for approval | Done |
| Date sent | 24 December 2026 |
| Client written approval | Pending |
| Build beyond first data slice | Paused |

**Client:** Sravani Koneru

**Submission date:** 24 December 2026

**Approval date:** Pending

**Approval evidence:** Awaiting written client response.
