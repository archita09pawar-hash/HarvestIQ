# HarvestIQ — Technical Design (Release 1.0)

**Client:** Sri Lakshmi Chilli Traders, Guntur  
**Project:** Dry Chilli Trading Analytics  
**Source:** LogicVeda BRD LV/DEL/BRD/2026-251, Version 1.0  
**Document status:** Revised draft — changes requested by client; resubmission pending  
**Version:** 0.3
**Revision summary:** Incorporates client feedback on lot-cost methodology, first-pass row accounting, variety 341 market mapping and uncoded-lot matching.  
**Prepared by:** [Your name]  
**Date prepared:** 26 December 2026

> This revised document addresses the four points raised by the client. It is resubmitted for review and is not evidence of approval. Keep build work beyond the first data slice paused until written client approval or written authorization to proceed is received.

## Data flow

1. **Input files:** Twelve monthly client ledger CSV exports for December 2025–November 2026 (4,350 rows as stated in the BRD), plus daily Agmarknet dry-chilli prices and arrivals for Guntur APMC from 1 December 2025 to the latest available date.
2. **Cleaning steps:** Preserve source files unchanged; load with file/row lineage; standardize transaction labels, dates, variety/grade/stalk labels and units using approved mappings; convert quantities to quintals and rates to ₹/quintal using the BRD rules; identify duplicates/test rows; assign every source row a disposition and reason; report exact used and set-aside counts by file and in total; remove farmer names and mobile numbers from all outputs outside raw files.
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
- **Purchase vs market:** compare the normalized purchase rate with the applicable same-day Guntur benchmark for the same variety. The BRD specifies Best → maximum, Medium → modal, Tallu → minimum, and Stemless → applicable market price plus 8%. For variety 341, use Guntur's Byadgi price when Guntur publishes it for the relevant date; otherwise use Guntur's Other category. Record which benchmark category was selected for each comparison. Other grade mappings not specified in the BRD still require confirmation.
- **Sales gross margin:** sale price less the average buying price of the same variety in that month. Confirm whether the average is simple or quantity-weighted before implementation.
- **Payment/receipt duration:** purchase date to payment date, and sale date to receipt date. Confirm which source field represents receipt date.
- **Cold-storage lot result:** compare every lot using the same cost and quantity basis. For each lot calculate:
  1. `buying_value = original_purchase_quantity_qtl × purchase_rate_per_qtl`.
  2. `holding_months = elapsed holding duration`, using one documented date and partial-month convention for every lot.
  3. `rent = original_bags × ₹180 × chargeable_seasons`. The BRD says ₹180 per bag per season, up to nine months. For planning, the proposed assumption is one full season charge for any started period of up to nine months, with a further season charge for each additional started nine-month period. Confirm this with the client before final calculation.
  4. `interest = buying_value × 12% × holding_months / 12`. Proposed assumption: simple interest, prorated by holding months, not compounded.
  5. `saleable_quantity_qtl = original_quantity_qtl × (1 − 0.01) ^ holding_months`. Proposed assumption: 1% compounded monthly on the remaining quantity. Confirm whether the client instead expects a simple 1% of original quantity per month.
  6. `total_carrying_cost = buying_value + rent + interest`.
  7. `effective_cost_per_saleable_qtl = total_carrying_cost / saleable_quantity_qtl`.
  8. `net_lot_result = allocated_sale_proceeds − total_carrying_cost`.

  Weight loss is reflected in the reduced saleable quantity and therefore the effective cost per saleable quintal; it is **not added again as a separate monetary charge** to total carrying cost, to avoid double-counting. Report lost quantity separately as a transparent explanatory measure.

  For partial sales, allocate sale proceeds and carrying costs to sold and unsold quantities using one approved proportional allocation rule, preserving the residual cost and quantity for remaining stock. Confirm the partial-month, partial-sale and unsold-stock conventions before publishing final lot results.

  **Illustrative example only (synthetic values, not client data):** 100 bags at 40 kg each = 40 qtl; buying value ₹4,00,000; six months held; one season rent assumption = ₹18,000; simple interest = ₹24,000; compounded 1% monthly weight loss leaves approximately 37.659 qtl saleable. Total carrying cost = ₹4,42,000 and effective cost = approximately ₹11,736.84 per saleable qtl. Actual net result then equals actual allocated sale proceeds less ₹4,42,000. This example demonstrates the method, not a finding about any client lot.
- **Purchase-date counterfactual:** compare the lot's actual storage outcome with the value/result from selling on the purchase date at the applicable yard benchmark. Confirm the precise cost and quantity basis with the client before publishing this measure.
- **Open-lot valuation:** latest valid matching yard price, with valuation date and any missing-data warning shown; this is a should-have requirement.

## First-pass source-row accounting

A read-only inspection of the supplied twelve CSV files confirmed **4,350 data rows**. The first-pass disposition scan found:

| Disposition | Rows | Treatment |
|---|---:|---|
| Retained for processing | 4,290 | Not identified as an exact duplicate copy or test row; still subject to the remaining validation rules |
| Exact duplicate copies | 53 | Set aside; exact full-row matches across the twelve files |
| Test rows | 7 | Set aside; identified by the test marker in the party-name field; no personal values are reproduced here |
| **Total source rows** | **4,350** | **Reconciles** |

The duplicate scan compared all 18 fields across all twelve files; it did not merely compare within each month. The 53 duplicate copies and seven test rows do not overlap. The 4,290 retained rows are a first-pass processing population, not a claim that every remaining row has passed all column, domain, financial and relational checks.

### Monthly first-pass reconciliation

| Source month | Source rows | Exact duplicate copies set aside | Test rows set aside | Retained for processing |
|---|---:|---:|---:|---:|
| Dec 2025 | 379 | 6 | 0 | 373 |
| Jan 2026 | 526 | 4 | 2 | 520 |
| Feb 2026 | 626 | 3 | 0 | 623 |
| Mar 2026 | 575 | 6 | 0 | 569 |
| Apr 2026 | 605 | 5 | 0 | 600 |
| May 2026 | 501 | 3 | 0 | 498 |
| Jun 2026 | 347 | 6 | 1 | 340 |
| Jul 2026 | 213 | 3 | 1 | 209 |
| Aug 2026 | 124 | 3 | 0 | 121 |
| Sep 2026 | 86 | 5 | 3 | 78 |
| Oct 2026 | 115 | 3 | 0 | 112 |
| Nov 2026 | 253 | 6 | 0 | 247 |
| **Total** | **4,350** | **53** | **7** | **4,290** |

**Additional exception flagged:** the first-pass scan found five groups among the retained rows in which a transaction number is reused for non-identical records (10 retained rows involved). These are not automatically discarded because a repeated transaction number alone does not prove that a record is invalid. They must be reviewed against the source slips/client rules. Use a stable source-row key (source file + row number) for lineage rather than assuming `TXN_NO` is globally unique.

The row disposition equation is: `4,350 source rows = 4,290 retained for processing + 53 exact duplicate copies set aside + 7 test rows set aside`. Any further rows set aside during full validation must be added to the final data-quality note with reason and affected count; the final accepted count may therefore change.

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

### Row-level accounting report (mandatory)

Every parsed data row receives one stable `source_row_id` based on source file and row number, plus exactly one final disposition:
- `USED_AS_IS`: included in analytical processing without a source-field correction;
- `USED_CORRECTED`: included after a documented, rule-based standardization/correction; original values remain traceable;
- `SET_ASIDE`: excluded from analytical processing with a mandatory reason code and explanation.

The report must preserve the first-pass counts above and be regenerated after every validation run. For each monthly source file and for all files combined it must show:
- source data rows;
- rows used as-is;
- rows used after documented correction;
- total rows used (`USED_AS_IS + USED_CORRECTED`);
- rows set aside, split by reason (for example exact duplicate, test row, invalid/unparseable record, unresolved mapping, or other approved reason);
- reconciliation difference, which must be zero.

The controlling equation is: `source data rows = rows used as-is + rows used corrected + rows set aside`. A corrected row remains a used row and must not be counted again as set aside. The initial source scan currently accounts for 4,350 rows as 4,290 retained for processing and 60 set aside (53 exact duplicate copies and 7 test rows). These are first-pass counts; they must be revalidated by the production ingestion pipeline and updated if further validation identifies additional rows to set aside.


## Client-confirmed business rules added in revision 0.2

1. **Variety 341 market benchmark:** compare with Guntur's `Byadgi` category where Guntur publishes a Byadgi observation for the relevant date; where it does not, compare with Guntur's `Other` category. Store the selected category and source observation with each comparison. Do not substitute a different market or silently carry forward a missing value.
2. **Storage lots without lot codes:** match using storage name and variety, then allocate against the oldest eligible stock first (FIFO) within that storage-name/variety match. Record the matching storage name, variety, candidate lot, allocation sequence, allocated quantity and method. If no eligible stock exists, the match is ambiguous, or the requested quantity exceeds available stock, set the affected allocation aside for review and report the reason; do not force an allocation.

These two rules are treated as client-confirmed based on the client's written feedback. Preserve the feedback in the project decision log, with the actual received date and message reference.

## Open decisions requiring client confirmation

- Whether Tallu sold to masala companies is compared with market prices.
- Benchmark mappings for grades not explicitly covered in the BRD.
- Confirm whether the proposed compounded monthly weight-loss calculation is correct or whether 1% should be applied to original quantity each month.
- Confirm whether the proposed simple, time-prorated interest calculation is correct.
- Confirm the rent charging convention for partial seasons and holdings beyond nine months.
- Confirm the partial-lot cost/proceeds allocation rule and treatment of unsold stock.
- Whether monthly average purchase price is simple or quantity-weighted.
- Which field represents sale receipt date.
- Market-name/commodity mapping and the policy for missing same-day prices.

Record answers in the project decision log and update this document when requirements change.

## Decision log

| ID | Decision / assumption | Status | Evidence / approver | Date |
|---|---|---|---|---|
| D-008 | Variety 341 uses Guntur Byadgi when published for the relevant date; otherwise Guntur Other | Client-confirmed | Written feedback from Sravani Koneru; retain the message reference | [Record actual received date] |
| D-009 | Uncoded lots are matched by storage name and variety, then oldest eligible stock first (FIFO) | Client-confirmed | Written feedback from Sravani Koneru; retain the message reference | [Record actual received date] |
| D-010 | Weight loss is compounded monthly: remaining quantity × 0.99 per month | Proposed assumption; approval pending | Confirm with client | Pending |
| D-011 | Interest is simple and prorated by holding months: buying value × 12% × months/12 | Proposed assumption; approval pending | Confirm with client | Pending |
| D-012 | Rent is ₹180 per original bag per started nine-month season | Proposed assumption; approval pending | Client confirmation required | Pending |
| D-013 | Weight loss is reflected through reduced saleable quantity and is not added again as a separate monetary cost | Proposed accounting treatment to avoid double-counting | Confirm with client/mentor | Pending |
| D-014 | Every source row has exactly one disposition; corrected rows count as used, not set aside | Proposed control implementing BRD row-accounting requirement | Reconciliation report | Pending |\n| D-015 | Five repeated transaction-number groups among retained rows (10 rows) require source-slip review; they are not automatically excluded | Open data-quality exception | First-pass source scan | Pending |

## Approval and build gate

| Item | Status |
|---|---|
| Design document committed to the team repository | Pending |
| Initial design sent to client | [Record actual date sent] |
| Client feedback received | [Record actual date received] |
| Revised design resubmitted to client | Pending |
| Revised send date | Pending |
| Client written approval / written OK to proceed | Pending |
| Build beyond the first data slice | **PAUSED until written approval or written OK is received** |

**Client contact in the BRD:** Sravani Koneru, through the Team Workspace.

**Approval record:** [Paste/link the written response or record the approval date and approver here.]

---

## Source and confidentiality note

This design is based on the internal LogicVeda BRD and delivery note. The project repository is intended to remain public. Before publishing this design, confirm that the client permits the business rules, financial methodology and client-identifying project details in a public repository. Never publish the BRD itself, client ledgers, farmer identities, phone numbers, credentials, private correspondence or other restricted information. Keep any public example data synthetic or anonymized.
