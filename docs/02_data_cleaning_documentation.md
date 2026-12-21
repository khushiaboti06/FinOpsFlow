# FinOpsFlow – Member 2 Final Documentation, Progress Report & Team Handoff

- **Project:** FinOpsFlow – Cloud Cost Intelligence & Unit Economics Engine
- **Role:** Member 2 – Data Cleaning & Preprocessing (`Monisha`)
- **Git Branch:** `monisha-cleaning`
- **Primary Notebook:** `02_data_cleaning.ipynb` (`76` cells: `33` code cells executed sequentially from a fresh kernel with `0` errors)
- **Cleaned Deliverables:**
  - `data/processed/focus_cleaned.parquet` (`765,775` bytes / `0.7303 MB`)
  - `data/processed/focus_cleaned.csv` (`6,902,128` bytes / `6.5824 MB`)

---

## Part 1: Final Technical Documentation (Task 1)

### 1. Official Dataset Source
- **Repository:** `FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data`
- **File Used:** `FOCUS-1.0/focus_sample_10000.csv`
- **Raw URL:** `https://raw.githubusercontent.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/refs/heads/main/FOCUS-1.0/focus_sample_10000.csv`
- **Provider Composition (`10,000` real-world anonymized FOCUS 1.0 records, zero synthetic data):**
  - `AWS`: `9,441` rows
  - `Microsoft`: `491` rows
  - `Oracle`: `68` rows
- **Billing Currency:** `USD` (`10,000` / `10,000` rows)
- **Raw Baseline:** `10,000` rows × `44` columns (`91,019` missing cells = `20.69%`; `27` columns with missing values; `17` complete columns). `raw_df` was never mutated.

### 2. Final Cleaned Dimensions & Schema
- **Final Dimensions (`df_cleaned`):** `10,000` rows × `43` columns (`ChargeClass` dropped in Day 2 because it was `100%` null).
- **Schema Breakdown (`43` columns aligned to FOCUS 1.0):**
  - **`4` UTC Datetime Columns (`datetime64[ns, UTC]`):** `BillingPeriodStart`, `BillingPeriodEnd`, `ChargePeriodStart`, `ChargePeriodEnd`
  - **`8` Numeric Columns (`float64`):** `BilledCost`, `EffectiveCost`, `ContractedCost`, `ListCost`, `ContractedUnitPrice`, `ListUnitPrice`, `ConsumedQuantity`, `PricingQuantity`
  - **`31` String Columns (`string`):**
    - `8` identifiers (`Id`, `BillingAccountId`, `SubAccountId`, `ResourceId`, `SkuId`, `SkuPriceId`, `RegionId`, `CommitmentDiscountId`)
    - `1` JSON key-value column (`Tags`)
    - `22` categorical/descriptive columns (`AvailabilityZone`, `BillingAccountName`, `BillingCurrency`, `ChargeCategory`, `ChargeDescription`, `ChargeFrequency`, `CommitmentDiscountCategory`, `CommitmentDiscountName`, `CommitmentDiscountStatus`, `CommitmentDiscountType`, `ConsumedUnit`, `InvoiceIssuerName`, `PricingCategory`, `PricingUnit`, `ProviderName`, `PublisherName`, `RegionName`, `ResourceName`, `ResourceType`, `ServiceCategory`, `ServiceName`, `SubAccountName`)

### 3. Missing-Value Analysis & Treatment (Days 2 & 7)
- **Baseline:** `91,019` missing cells across `27` of `44` columns (`outputs/cleaning/missing_values_summary.csv`).
- **Treatment Applied (`outputs/cleaning/day2_missing_values_summary.csv`):**
  - **Dropped `1` Column (`10,000` null cells removed):** `ChargeClass` (`10,000 / 10,000` = `100.00%` missing).
  - **Context-Aware & Safe Categorical/JSON Fills (`10` columns, `41,357` null cells resolved):**
    - `RegionName` (`40` nulls): `36` filled with `"Global"` where `RegionId == "global"` (Amazon Route 53); `4` filled with `"Not Applicable"` where `ChargeCategory == "Tax"`.
    - `CommitmentDiscountCategory`, `CommitmentDiscountType`, `CommitmentDiscountStatus` (`9,971` nulls each): filled with `"Not Applicable"` for non-commitment rows.
    - `ResourceType` (`8,043` nulls on AWS): filled with `"Unspecified"`.
    - `Tags` (`3,221` nulls): filled with `"{}"` (valid empty JSON dictionary matching existing tag strings).
    - `BillingAccountName` (`68` Oracle rows), `PricingCategory` (`68` Oracle rows), `PublisherName` (`3` Microsoft reservation rows), `ServiceCategory` (`1` Oracle `ODSP` row): filled with `"Unknown"`.
  - **Intentionally Retained as `NaN` (`16` columns, `39,662` cells = `9.22%` of `430,000` cells):**
    - *Acceptable conditional/optional (`11` columns, `39,437` nulls):* `CommitmentDiscountName` (`9,997`), `CommitmentDiscountId` (`9,971`), `ResourceName` (`9,509`), `AvailabilityZone` (`8,904`), `ResourceId` (`868`), `SkuPriceId` (`104`), `ConsumedQuantity` (`36`), `ConsumedUnit` (`36`), `PricingQuantity` (`4`), `PricingUnit` (`4`), `SkuId` (`4`).
    - *Context-dependent provider omissions (`4` columns, `224` nulls):* `ContractedUnitPrice` (`72`), `RegionId` (`72`), `ContractedCost` (`68`), `ListUnitPrice` (`12`).
    - *Investigation caveat (`1` column, `1` null):* `ListCost` (`1` missing on Oracle `ORALB` row `Id 5183576` where `BilledCost = 0.0213`).
  - **Rule Followed:** Zero rows were deleted due to missingness, and no missing numeric cost/price/quantity values were replaced with `0`.

### 4. Duplicate Investigation & Decisions (Day 3)
- **Audit Results (`outputs/cleaning/day3_duplicate_analysis_summary.csv`):**
  - **Exact Full-Row Duplicates:** `0` in `raw_df` (`44` columns) and `0` in `df_cleaned` (`43` columns).
  - **Primary Key `Id`:** `10,000` unique non-null values (`2,080` to `5,487,941`), confirming the dataset is a 10,000-row sample from a multi-million-row FOCUS export.
  - **Content-Level Matches (all `42` non-`Id` columns identical):** `21` groups (`45` involved rows, `24` extra rows; `19` AWS Systems Manager `$0.000005` Parameter API rows, `1` AWS EC2 NAT Gateway zero-cost row, `4` Microsoft VMSS/Azure ML lines). Each has a distinct source `Id` separated across the underlying source table.
  - **Core Billing-Key Matches (`11` key columns):** `24` groups (`51` involved rows, `27` extra rows) — includes the `21` non-`Id` groups above plus `3` groups (`6` rows: `2` AWS S3 pairs, `1` Microsoft Azure ML pair) where `Tags` differ across distinct applications/business units.
- **Decision:** Preserved all `10,000` rows (`0` removed). Removing rows by billing key or non-`Id` content would falsely drop distinct tagged allocations and discrete hourly/daily billing events.

### 5. Data Type Corrections (Day 4)
- **Reference:** `outputs/cleaning/day4_data_type_summary.csv` (`35` columns updated/standardized, `8` retained as `float64`).
- **Period Columns (`4`):** `BillingPeriodStart`, `BillingPeriodEnd`, `ChargePeriodStart`, `ChargePeriodEnd` converted from `object` to `datetime64[ns, UTC]` (`0` `NaT` values).
- **Financial & Quantity Columns (`8`):** Verified `pd.to_numeric(..., errors="coerce")` introduces `0` new `NaN`s and retained `float64` precision.
- **Identifiers (`8`):** Converted `Id` from `int64` to `string` and standardized the remaining `7` identifier columns from `object` to `string` so numeric-looking IDs (`Id`, `BillingAccountId`, `SubAccountId`, `SkuId`, `SkuPriceId`) are never treated as quantities.
- **`Tags` (`1`):** Validated `10,000 / 10,000` rows via `json.loads()` as valid JSON dictionaries (`3,221` empty `{}`, `6,779` populated spanning `57` unique tag keys) and cast to `string`.
- **Categorical/Descriptive (`22`):** Cast from `object` to explicit `string` dtype with `0` new nulls introduced.

### 6. Inconsistent-Value Handling (Day 5)
- **Reference:** `outputs/cleaning/day5_inconsistency_validation_summary.csv`.
- **Confirmed Corrections Applied (`69` cell updates):**
  1. `ChargeFrequency` (`68` Oracle rows): `"Usage-based"` → `"Usage-Based"` to match FOCUS 1.0 controlled vocabulary (`"Usage-Based"`: `9,968`, `"One-Time"`: `32`).
  2. `ServiceCategory` (`1` Oracle `ORALB` row): `"Others"` → `"Other"` to match FOCUS 1.0 singular `"Other"` (`529` total rows).
- **Provider-Native Values Intentionally Preserved:**
  - `RegionName = "Any"` (`4` AWS `AmazonCloudWatch`/`AWS WAF` rows where `RegionId == "global"`): reviewed against FOCUS 1.0 (`RegionName` is a provider-assigned display name with no controlled vocabulary) and preserved as AWS's native label.
  - Oracle `RegionName` codes (`us-sanjose-1`: `61`, `us-phoenix-1`: `7`), Azure `ResourceType` labels (`Data Factory pipeline`, `Data factory (V2)`), `ConsumedUnit`/`PricingUnit` (`50` provider-native strings), `ResourceId`/`ResourceName` case pairs (`1` pair each), `ChargeDescription` spacing (`117` rows), and `Tags` key whitespace (`126` rows, including `101` Microsoft rows containing both `"org"` and `" org"`).

### 7. Validation & Quality Checks (Days 6 & 9)
- **Day 6 Validation (`outputs/cleaning/day6_data_validation_summary.csv`):** `13` checks executed — `12 PASS`, `1 FAIL` (`CHK-07` documented exception, `0` silent fixes):
  - `CHK-01` to `CHK-06`, `CHK-08` to `CHK-13`: **PASS** (`0` exceptions) covering shape `(10000, 43)`, `Id` uniqueness, Day 4 dtypes, `0` exact duplicates, `0` `NaT`s, positive period durations (`Start < End`), `0` infinities, `198` negative records preserved, `10,000` valid `Tags` JSON dicts, `39,662` Day 2 missingness preserved, FOCUS 1.0 vocabularies (`ChargeCategory`, `ChargeFrequency`, `ServiceCategory`, `BillingCurrency`), and exact financial reconciliation.
  - `CHK-07` (Temporal Boundary Containment): **FAIL (`2` exceptions, preserved)** — `2` Oracle `Usage` rows (`Id 5193959`, `5209107`) have `ChargePeriodStart` 1–2 hours before `BillingPeriodStart` (`2024-09-30 22:00/23:00 UTC` billed in `2024-10-01` cycle). Preserved without altering timestamps.
- **Day 9 Fresh-Kernel Review (`outputs/cleaning/day9_final_notebook_review_summary.csv`):** `8 / 8 PASS`, sequential fresh-kernel execution `1..33` with `0` errors; `3` minor notebook hygiene fixes (centralized `json` import, removed redundant `Path` import, replaced unused `key_vals` variable).

### 8. Outlier, Negative Record & Precision Preservation (Day 7)
- **Reference:** `outputs/cleaning/day7_data_quality_refinement_summary.csv`.
- **Statistical Outliers:** Cloud cost/quantity distributions are heavily right-skewed (`BilledCost` median `$0.00`, `Q3 = $0.00025`, `max = $17.53536`; `ConsumedQuantity` `max = 108,000 Lambda-GB-Seconds`; `2,314` `BilledCost` rows outside `1.5×IQR`). All extreme records and `4` amortized commitment rows (`BilledCost = $0.0`, `EffectiveCost > $0.0`) were verified as valid and **preserved intact**.
- **Negative Billing Records (`198` rows preserved):**
  - `32` AWS One-Time `Credit` rows (`BilledCost` sum `-98.597997`, `EffectiveCost` sum `-100.000000`, includes `32` negative `ListUnitPrice`/`ContractedUnitPrice` values)
  - `12` Oracle `Adjustment` rows (`BilledCost` sum `-3.745963`, `EffectiveCost` sum `-4.000000`, `ConsumedQuantity` sum `-519.641667`)
  - `154` Microsoft `Usage` rows (`149` negative `BilledCost` summing to `-27.470544`, `5` zero-cost rows with negative `ConsumedQuantity`, total `ConsumedQuantity` sum `-280.023434`)

### 9. CSV & Parquet Exports (Day 8)
- **Reference:** `outputs/cleaning/day8_export_validation_summary.csv` (`9 PASS`, `1 SKIPPED` for DuckDB because `duckdb` is not installed in the Python environment).
- **Files Created:**
  - `data/processed/focus_cleaned.csv`: `6,902,128` bytes (`6.5824 MB`)
  - `data/processed/focus_cleaned.parquet`: `765,775` bytes (`0.7303 MB`, PyArrow Snappy — **`9.01x` smaller** than CSV)
- **Round-Trip Validation:** Both `focus_cleaned.parquet` and schema-aware `focus_cleaned.csv` return `.equals(df_cleaned) == True` with `0.0` drift across all four financial totals.

### 10. Limitations & Known Exceptions
1. **Upstream `EffectiveCost` Integer Rounding (AWS & Oracle):** In the official FOCUS 1.0 sample dataset, AWS (`11` unique values) and Oracle (`4` unique values) `EffectiveCost` values are integer-rounded, causing `6,195` sub-`$0.50` rows (`6,158` AWS + `37` Oracle) with `BilledCost > 0` to report `EffectiveCost = 0.0`. Microsoft retains full decimal precision (`245` unique values).
2. **Oracle Month-Boundary Cutoff (`CHK-07`, `2` rows):** `Id 5193959` (`BLOCK_STORAGE`) and `Id 5209107` (`COMPUTE`) have `ChargePeriodStart` on `2024-09-30 22:00/23:00 UTC` under `BillingPeriodStart = 2024-10-01 00:00 UTC`.
3. **Oracle Export Field Omissions (`68` rows):** All `68` Oracle rows omit `ContractedCost`, `ContractedUnitPrice`, `RegionId`, `SkuPriceId`, `BillingAccountName`, and `PricingCategory` (`1` row also omits `ListCost` and `ListUnitPrice`, and `1` row omits `ServiceCategory`).
4. **Content-Identical Non-`Id` Rows (`24` extra rows across `21` groups):** Preserved as distinct billing events carrying unique source `Id`s.
5. **Sample Scope & Currency:** Represents a `10,000`-row sample (`Id` `2,080` to `5,487,941`) entirely in `USD`; unit economics and totals reflect this sample rather than a full production monthly bill.
6. **Optional DuckDB Check Skipped:** `duckdb` was not installed, so Parquet validation was completed via `pyarrow 21.0.0` instead.

---

## Part 2: Final 10-Day Progress Report (Task 2)

| Day | Focus Area | Commit | Key Outcome & Deliverable |
| :--- | :--- | :--- | :--- |
| **Day 1** | Setup & Initial Inspection | `4cfc462` | Created project structure, loaded `FOCUS-1.0/focus_sample_10000.csv`, saved `column_schema_summary.csv`, `missing_values_summary.csv`, `duplicate_records_summary.csv`. |
| **Day 2** | Missing Value Analysis & Treatment | `eb33d01` | Dropped 100% null `ChargeClass`, applied `41,357` justified categorical/geographic fills, preserved `39,662` numeric/ID/conditional nulls, saved `day2_missing_values_summary.csv`. |
| **Day 3** | Duplicate Investigation & Handling | `1beee9b` | Confirmed `0` exact duplicates; investigated `24` non-`Id` content matches and `3` tag-differing key pairs; preserved all `10,000` rows; saved `day3_duplicate_analysis_summary.csv`. |
| **Day 4** | Data Type Corrections | `625e8d8` | Cast `4` period columns to `datetime64[ns, UTC]`, `Id` + `30` text/JSON columns to `string`, kept `8` numeric columns as `float64`, validated `10,000` `Tags` dicts, saved `day4_data_type_summary.csv`. |
| **Day 5** | Inconsistent & Invalid Value Handling | `0f5d5c3` | Fixed `ChargeFrequency` (`68`) and `ServiceCategory` (`1`) per FOCUS 1.0; preserved AWS `RegionName='Any'` (`4`), `Tags` keys, and `198` negative rows; saved `day5_inconsistency_validation_summary.csv`. |
| **Day 6** | Data Validation & Quality Checks | `88fb59b` | Executed `13` checks (`12 PASS`, `1 FAIL` documented month-boundary caveat `CHK-07`), saved `day6_data_validation_summary.csv`. |
| **Day 7** | Further Cleaning & Quality Refinement | `9853722` | Classified remaining `39,662` nulls, audited IQR outliers & `EffectiveCost` rounding, confirmed `0` artificial changes needed, saved `day7_data_quality_refinement_summary.csv`. |
| **Day 8** | Cleaned Dataset Export | `c0042e0` | Exported `focus_cleaned.csv` (`6.5824 MB`) & `focus_cleaned.parquet` (`0.7303 MB`), verified round-trip `.equals() == True`, saved `day8_export_validation_summary.csv`. |
| **Day 9** | Final Notebook Review & Reproducibility | `dd7f655` | Cleaned `3` code-hygiene items, re-ran all `76` cells (`33` code) cleanly from fresh kernel, added final overview, saved `day9_final_notebook_review_summary.csv`. |
| **Day 10** | Final Documentation & Team Handoff | *(Pending Approval)* | Created consolidated documentation, 10-day progress summary, and Member 3/4 handoff guide in `docs/02_data_cleaning_documentation.md`; verified all artifacts. |

### Verified Final Metrics Summary
- **Cleaned Dataset Shape:** `10,000` rows × `43` columns (`0` rows dropped)
- **Remaining Missing Cells:** `39,662` across `16` columns (no zero-imputation of financial `NaN`s)
- **Column Dtypes:** `4` UTC datetime (`datetime64[ns, UTC]`), `8` `float64`, `31` `string`
- **Identifier & Duplicate Integrity:** `10,000` unique, non-null `Id` values; `0` exact duplicate rows
- **Financial Totals Preserved (Exact Parity with `raw_df`):**
  - `BilledCost`: `151.4301` (`151.430091`)
  - `EffectiveCost`: `101.3619` (`101.361890`)
  - `ContractedCost`: `91.1413` (`91.141314`)
  - `ListCost`: `158.7070` (`158.707028`)
- **Exports & Compression:** CSV (`6,902,128` bytes) and Parquet (`765,775` bytes) validated (`Parquet` is **`9.01x` smaller** than CSV)
- **Domain Preservation:** All `198` legitimate negative-value billing rows and provider-native records (`AWS`, `Microsoft`, `Oracle`) preserved intact.

---

## Part 3: Team Handoff Guide (Task 3)

### 1. Cleaned Deliverable Locations
- **Recommended (Schema-Preserved):** `data/processed/focus_cleaned.parquet`
- **Interchange (Plain-Text):** `data/processed/focus_cleaned.csv`
- **Audit Reports:** `outputs/cleaning/` (`11` CSV files covering Days 1–9)

### 2. How Other Members Should Load the Files
- **Option A — Parquet (Recommended for Python / Pandas / DuckDB / BI):**
  ```python
  import pandas as pd

  df = pd.read_parquet("data/processed/focus_cleaned.parquet", engine="pyarrow")
  # Automatically restores 4 datetime64[ns, UTC], 8 float64, and 31 string columns
  ```
- **Option B — Schema-Aware CSV (When CSV is required):**
  ```python
  import pandas as pd

  date_cols = ["BillingPeriodStart", "BillingPeriodEnd", "ChargePeriodStart", "ChargePeriodEnd"]
  num_cols = [
      "BilledCost", "EffectiveCost", "ContractedCost", "ListCost",
      "ContractedUnitPrice", "ListUnitPrice", "ConsumedQuantity", "PricingQuantity"
  ]
  # Read header first to map remaining 31 columns (including Id) as string
  all_cols = pd.read_csv("data/processed/focus_cleaned.csv", nrows=0).columns
  str_cols = [c for c in all_cols if c not in date_cols + num_cols]
  dtypes = {c: "string" for c in str_cols} | {c: "float64" for c in num_cols}

  df = pd.read_csv("data/processed/focus_cleaned.csv", dtype=dtypes, parse_dates=date_cols)
  ```
  > *Warning:* A bare `pd.read_csv("data/processed/focus_cleaned.csv")` without `dtype`/`parse_dates` turns `Id` back into `int64` and timestamps into plain `object` strings.

### 3. Schema & Missing-Value Considerations for Downstream Analysis
1. **Use `dropna()` / explicit null-handling on numeric columns:** `ContractedCost` (`68` nulls), `ContractedUnitPrice` (`72`), `ListCost` (`1`), `ListUnitPrice` (`12`), `ConsumedQuantity` (`36`), and `PricingQuantity` (`4`) contain intentional `NaN`s—do not treat `NaN` as `$0`.
2. **Account for AWS & Oracle `EffectiveCost` Rounding:** Prefer `BilledCost` when analyzing micro-cent AWS/Oracle line items, or explicitly document the `6,195` sub-`$0.50` rows where `EffectiveCost == 0.0` in this FOCUS 1.0 sample.
3. **Preserve Negative Rows & `ChargeCategory` Filtering:** Credits (`32`), Adjustments (`28`), and Microsoft negative Usage rows (`154`) must be included in net spend totals, or filtered intentionally by `ChargeCategory` / sign for gross usage vs. net spend views.
4. **Filter by `BillingCurrency` Before Summing:** Currently `100%` `USD`, but always group by `BillingCurrency` for multi-currency safety.
5. **Parsing `Tags`:** Every row in `Tags` is a valid JSON object string (`"{}"` for untagged rows). Note that `101` Microsoft rows contain both `"org"` and `" org"` keys, and `"Project"`/`"project"`/`"Project "` vary in casing/whitespace.
6. **Temporal Aggregation:** If filtering strictly by `ChargePeriodStart`, be aware of the `2` Oracle rows (`2024-09-30 22:00/23:00 UTC`) that belong to the `2024-10-01` billing period.

### 4. Guidance for Member 3 & Member 4
- **Member 3 (`03_cost_analysis.ipynb` – Cost & Unit Economics Engine):**
  - Load `data/processed/focus_cleaned.parquet` to compute provider/service spend (`BilledCost`, `EffectiveCost`), discount/commitment savings (`ListCost` vs. `BilledCost` where `ListCost` is non-null, and `CommitmentDiscountStatus == "Used"`), unit cost benchmarks (`BilledCost / ConsumedQuantity` where `ConsumedQuantity > 0`), and tag allocation coverage (`Tags != "{}"`).
- **Member 4 (`04_dashboard.ipynb` – FinOps Dashboard):**
  - Use `data/processed/focus_cleaned.parquet` (or the schema-aware CSV load) for fast visual aggregations by `ProviderName`, `ServiceCategory`, `ServiceName`, `RegionName`, `ChargeCategory`, and `ChargePeriodStart` time series, surfacing data-quality caveats (e.g., `Unknown`/`Unspecified`/`Not Applicable` labels and negative credit offsets) cleanly in KPI tooltips.

### 5. Scope Clarification (FOCUS Sample vs. Raw Cloud Ingestion)
- The official `FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data` dataset (`focus_sample_10000.csv`) is **already pre-formatted in FOCUS 1.0 schema**.
- **Raw AWS CUR / Azure Cost Management / OCI native billing ingestion and cross-cloud schema normalization** (mapping raw provider billing exports into FOCUS 1.0 columns) are **broader team-level architectural requirements** and were **not** part of this Member 2 cleaning pipeline.
