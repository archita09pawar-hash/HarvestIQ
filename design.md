# HarvestIQ — Technical Design (Release 1.0)

**Client:** Sri Lakshmi Chilli Traders, Guntur  
**Project:** Dry Chilli Trading Analytics  
**Source:** LogicVeda BRD LV/DEL/BRD/2026-251, Version 1.0  
**Document status:** Revised draft — changes requested by client; resubmission pending  
**Version:** 0.5
**Revision summary:** Records Sravani Koneru's written design approval and the conditions on the 70 set-aside rows and the development hold.  
**Prepared by:** Archita Pawar 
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
- **Cold-storage lot result — all three holding effects are included in every lot comparison:** each lot's cost includes **rent, weight loss and interest**. They are not optional dashboard annotations. The same calculation basis must be applied to every lot.
  1. `buying_value = original_purchase_quantity_qtl × purchase_rate_per_qtl`.
  2. `rent_cost = original_bags × ₹180 × chargeable_seasons`, using the BRD's ₹180 per bag per season rule (up to nine months). For the worked example below, one season charge is assumed for a six-month hold. The charging convention for partial seasons and holds beyond nine months remains an assumption to confirm.
  3. `interest_cost = buying_value × 12% × holding_months / 12`. Proposed assumption: simple interest prorated by months, not compounded.
  4. `saleable_quantity_qtl = original_quantity_qtl × (1 − 1%) ^ holding_months`. Proposed assumption: 1% compounded monthly on the remaining quantity. This represents the weight-loss cost through reduced saleable quantity.
  5. `total_lot_cost = buying_value + rent_cost + interest_cost`. This total includes rent and interest in currency and includes the effect of weight loss through the reduced saleable quantity used to calculate effective cost.
  6. `effective_cost_per_saleable_qtl = total_lot_cost / saleable_quantity_qtl`.
  7. `net_lot_result = allocated_sale_proceeds − total_lot_cost`. The actual sale proceeds must be based on the quantity actually saleable after weight loss and allocated to the lot.

  Weight loss must not be added again as a separate monetary charge after reducing saleable quantity, because that would double-count it. Report lost quantity separately for transparency. For partial sales, allocate sale proceeds and lot costs consistently between sold and unsold quantities; the allocation rule must be recorded and applied identically across lots.

  **Worked example (illustrative only; not client data):**

  - Original lot: 100 bags × 40 kg = 4,000 kg = 40 quintals.
  - Assumed purchase rate: ₹10,000 per quintal.
  - Buying value: 40 × ₹10,000 = **₹4,00,000**.
  - Holding period: 6 months.
  - Rent assumption: one season × 100 bags × ₹180 = **₹18,000**.
  - Interest assumption: ₹4,00,000 × 12% × 6/12 = **₹24,000**.
  - Saleable quantity after 1% compounded monthly loss: 40 × 0.99^6 = **37.6592 quintals** (approximately).
  - Total lot cost including rent and interest: ₹4,00,000 + ₹18,000 + ₹24,000 = **₹4,42,000**.
  - Effective cost per saleable quintal: ₹4,42,000 ÷ 37.6592 = **₹11,736.84/qtl** (approximately).
  - If the lot's allocated sale proceeds were ₹4,60,000 (illustrative only), net lot result = ₹4,60,000 − ₹4,42,000 = **₹18,000**.

  The worked example demonstrates explicitly that rent, weight loss and interest are included in the lot comparison. The compounding, interest and rent-period conventions are proposed assumptions, not confirmed client rules, and are listed in the decision log.
- **Purchase-date counterfactual:** compare the lot's actual storage outcome with the value/result from selling on the purchase date at the applicable yard benchmark. Confirm the precise cost and quantity basis with the client before publishing this measure.
- **Open-lot valuation:** latest valid matching yard price, with valuation date and any missing-data warning shown; this is a should-have requirement.

## Source-row disposition and reconciliation

The supplied twelve CSV files were re-inspected together. The reconciliation below is the final disposition for the current design-review snapshot. Every source data row has exactly one disposition.

**Overall reconciliation:**

| Disposition | Rows | Treatment |
|---|---:|---|
| Used for processing | 4,280 | Retained for downstream validation and analysis |
| Set aside — exact duplicate copies | 53 | Excess copies of identical full-row records; one copy is retained |
| Set aside — test rows | 7 | Test records identified by the test marker in `PARTY_NAME` |
| Set aside — repeated transaction-number conflicts | 10 | Both rows in each of five repeated transaction-number groups; quantities conflict and cannot safely be resolved from the CSV alone |
| **Total set aside** | **70** | |
| **Total source rows** | **4,350** | **Reconciles: 4,280 + 70 = 4,350** |

Exact duplicates were identified across all twelve files using all 18 source columns after trimming surrounding whitespace. The 53 count is the number of excess copies set aside, not the number of rows in duplicate groups. Test rows were identified by the `TEST` / `test entry` marker in the party-name field. The categories above are mutually exclusive.

### Monthly reconciliation

| Source month | Source rows | Used | Duplicate copies set aside | Test rows set aside | Repeated-TXN rows set aside | Total set aside |
|---|---:|---:|---:|---:|---:|---:|
| Dec 2025 | 379 | 373 | 6 | 0 | 0 | 6 |
| Jan 2026 | 526 | 518 | 4 | 2 | 2 | 8 |
| Feb 2026 | 626 | 623 | 3 | 0 | 0 | 3 |
| Mar 2026 | 575 | 567 | 6 | 0 | 2 | 8 |
| Apr 2026 | 605 | 598 | 5 | 0 | 2 | 7 |
| May 2026 | 501 | 496 | 3 | 0 | 2 | 5 |
| Jun 2026 | 347 | 340 | 6 | 1 | 0 | 7 |
| Jul 2026 | 213 | 209 | 3 | 1 | 0 | 4 |
| Aug 2026 | 124 | 121 | 3 | 0 | 0 | 3 |
| Sep 2026 | 86 | 78 | 5 | 3 | 0 | 8 |
| Oct 2026 | 115 | 112 | 3 | 0 | 0 | 3 |
| Nov 2026 | 253 | 245 | 6 | 0 | 2 | 8 |
| **Total** | **4,350** | **4,280** | **53** | **7** | **10** | **70** |

### Treatment of the five repeated transaction-number groups

The scan found five groups, each containing two non-identical rows with the same transaction number. In each group, the quantity differs while other transaction attributes, including the recorded amount, do not provide a safe basis to determine which quantity is correct. **Both rows in each group (all ten rows) are set aside from processing pending source-slip/client verification.** Neither row is silently selected as correct.

| Case | Source file | CSV line numbers (header is line 1) | Final disposition | Reason |
|---|---|---|---|---|
| RT-01 | `SLCT_ledger_2026_01.csv` | 42 and 131 | Both rows set aside | Same transaction number; conflicting quantities; source verification required |
| RT-02 | `SLCT_ledger_2026_03.csv` | 98 and 535 | Both rows set aside | Same transaction number; conflicting quantities; source verification required |
| RT-03 | `SLCT_ledger_2026_04.csv` | 561 and 568 | Both rows set aside | Same transaction number; conflicting quantities; source verification required |
| RT-04 | `SLCT_ledger_2026_05.csv` | 141 and 372 | Both rows set aside | Same transaction number; conflicting quantities; source verification required |
| RT-05 | `SLCT_ledger_2026_11.csv` | 74 and 213 | Both rows set aside | Same transaction number; conflicting quantities; source verification required |

A restricted row-level exception register should retain the source filename and CSV row number for each affected row. Do not publish farmer names, mobile numbers, or the raw ledger rows in the public repository.

**Meaning of “used”:** 4,280 rows are admitted to the processing population after the above source-level exclusions. They remain subject to the downstream schema, domain, date, unit, amount, market-mapping and relational validation checks. Any additional exclusion found by those checks must be separately reported and the reconciliation updated before the dataset is described as fully validated. The counts above are not a claim that every retained row has passed every analytical validation.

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

The report must preserve the source-row disposition counts above and be regenerated after every validation run. For each monthly source file and for all files combined it must show:
- source data rows;
- rows used as-is;
- rows used after documented correction;
- total rows used (`USED_AS_IS + USED_CORRECTED`);
- rows set aside, split by reason (for example exact duplicate, test row, invalid/unparseable record, unresolved mapping, or other approved reason);
- reconciliation difference, which must be zero.

The controlling equation is: `source data rows = rows used as-is + rows used corrected + rows set aside`. A corrected row remains a used row and must not be counted again as set aside. For this review snapshot, the 4,280 used rows have not yet been split into used-as-is versus used-corrected; that breakdown must be produced by the ingestion pipeline. The source-level disposition currently accounts for all 4,350 rows: 4,280 used for processing and 70 set aside (53 exact duplicate copies, 7 test rows and 10 rows in five repeated-transaction-number conflict groups). The monthly reconciliation and case-level reasons are recorded in the Source-row disposition section above.


## Client-confirmed business rules and BRD benchmark rules

1. **Variety 341 market benchmark:** compare with Guntur's `Byadgi` category where Guntur publishes a Byadgi observation for the relevant date; where it does not, compare with Guntur's `Other` category. Store the selected category and source observation with each comparison. Do not substitute a different market or silently carry forward a missing value.
2. **Storage lots without lot codes:** match using storage name and variety, then allocate against the oldest eligible stock first (FIFO) within that storage-name/variety match. Record the matching storage name, variety, candidate lot, allocation sequence, allocated quantity and method. If no eligible stock exists, the match is ambiguous, or the requested quantity exceeds available stock, set the affected allocation aside for review and report the reason; do not force an allocation.

The variety 341 and uncoded-lot rules are treated as client-confirmed based on Sravani Koneru's written feedback. The Tallu-to-Guntur-minimum rule is recorded in the BRD. Preserve the client feedback in the project decision log, with the actual received date and message reference.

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
| D-008 | Variety 341 uses Guntur Byadgi when published for the relevant date; otherwise Guntur Other | Client-confirmed | Written feedback from Sravani Koneru | 26 Dec 2026 |
| D-009 | Uncoded lots are matched by storage name and variety, then oldest eligible stock first (FIFO) | Client-confirmed | Written feedback from Sravani Koneru | 26 Dec 2026 |
| D-010 | Weight loss is compounded monthly: remaining quantity × 0.99 per month | Proposed assumption; approval pending | Confirm with client | Pending |
| D-011 | Interest is simple and prorated by holding months: buying value × 12% × months/12 | Proposed assumption; approval pending | Confirm with client | Pending |
| D-012 | Rent is ₹180 per original bag per started nine-month season | Proposed assumption; approval pending | Client confirmation required | Pending |
| D-013 | Weight loss is reflected through reduced saleable quantity and is not added again as a separate monetary cost | Proposed accounting treatment to avoid double-counting | Confirm with client/mentor | Pending |
| D-014 | Every source row has exactly one disposition; corrected rows count as used, not set aside | Applied in source-level reconciliation | 4,350 = 4,280 used + 70 set aside | 26 Dec 2026 |
| D-015 | All ten rows in five repeated-TXN groups are set aside pending source-slip verification; neither conflicting row is selected | Applied for this review snapshot | Five conflict cases RT-01 to RT-05; restricted row-level exception register | 26 Dec 2026 |
| D-016 | Tallu is benchmarked against Guntur minimum price | BRD-confirmed rule | BRD business rules, grade benchmark section | 26 Dec 2026 |
| D-017 | No buyer-specific override is applied to Tallu sold to masala companies; the same Guntur minimum benchmark is used | Proposed interpretation of the Tallu rule; client confirmation requested | BRD states Tallu → minimum; no separate buyer override supplied | Pending |\n
| D-018 | The 70 set-aside rows (53 duplicate copies, 7 test rows, 10 repeated-TXN conflict rows) remain set aside until source checks close; any change must be reported to Sravani in writing | Client-approved condition | Sravani Koneru's written approval | 26 Dec 2026 |
## Client design approval and conditions

**Approval status:** Design approved by Sravani Koneru, subject to the conditions below. This approval is for the design as described in the team's response; it is not authorization to proceed with development beyond the first data slice.

### Approved business rules

1. Rent, weight loss and interest must be included in every cold-storage lot cost comparison.
2. Variety 341 must be compared with Guntur Byadgi where published for the relevant date; otherwise use Guntur Other.
3. Lots without codes must be matched by storage name and variety, then allocated to the oldest eligible stock first (FIFO).
4. Tallu must be compared against the Guntur minimum price.

### Mandatory source-row hold and change control

- The **70 set-aside rows remain set aside** until the relevant source checks are closed. This includes 53 exact duplicate copies, 7 test rows and all 10 rows in the five repeated-transaction-number conflict cases.
- No set-aside row may be restored to processing, reclassified, or removed from the set-aside count without completing and documenting the source check.
- **Any change to the 70-row set-aside count must be reported to Sravani in writing**, with the affected source file/row references, reason for the change, evidence reviewed, old count, new count and resulting used/set-aside reconciliation.
- Until the source checks are closed, the source-level reconciliation remains **4,280 used + 70 set aside = 4,350 source rows**.

### Development authorization

Development beyond the first data slice remains **PAUSED**. The team's design approval is not permission to proceed. Work may move beyond the first slice only after Sravani provides separate written authorization to proceed. Record that authorization and its date before lifting the hold.

**Approval evidence:** Sravani Koneru's written approval message in the LogicVeda Team Workspace.  
**Approval received date:** 26 December 2026.

## Approval and build gate

| Item | Status |
|---|---|
| Design document committed to the team repository | Pending |
| Initial design sent to client | [Record actual date sent] |
| Client feedback received | [Record actual date received] |
| Revised design resubmitted to client | [Record actual resubmission date] |
| Revised send date | [Record actual resubmission date] |
| Client design approval | Approved — 26 December 2026, subject to recorded conditions |\n| Separate written authorization to proceed beyond first data slice | Pending — development remains paused |
| Build beyond the first data slice | **PAUSED until written approval or written OK is received** |

**Client contact in the BRD:** Sravani Koneru, through the Team Workspace.

**Approval record:** [Paste/link the written response or record the approval date and approver here.]

---

## Source and confidentiality note

This design is based on the internal LogicVeda BRD and delivery note. The project repository is intended to remain public. Publish only this sanitized design and synthetic examples; do not publish the raw ledgers, the restricted row-level exception register, farmer identities, mobile numbers or private correspondence. Never publish the BRD itself, client ledgers, farmer identities, phone numbers, credentials, private correspondence or other restricted information. Keep any public example data synthetic or anonymized.
