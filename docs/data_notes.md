# Data notes

Every quirk found in the raw data, and what the pipeline does about it. Evidence for the CIHI notes is in `analysis/01_profile_raw.ipynb`.

## Sources

| Source | File in `data/raw/` | Published | Used for |
|---|---|---|---|
| CIHI, *Wait Times for Priority Procedures in Canada, 2008 to 2025 — Data Tables* (XLSX) | `cihi_wait_times_2008_2025.xlsx` | Nov 26, 2026 | All wait-time results (main source) |
| CIHI, *Wait Times for Priority Procedures in Canada, 2008 to 2024 — Data Tables* (XLSX) | `cihi_wait_times_2008_2024.xlsx` | Jun 12, 2025 | Checking revisions only. Not loaded. |
| Statistics Canada, Table 17-10-0005-01, *Population estimates on July 1, by age and gender* (CSV) | `statcan/17100005.csv` | Annual | Population for per-100,000 rates |

Download links:
- CIHI 2008–2025: https://www.cihi.ca/sites/default/files/document/wait-times-priority-province-canada-2008-2025-data-tables-en.xlsx
- CIHI 2008–2024: https://www.cihi.ca/sites/default/files/document/wait-times-priority-procedures-in-canada-2025-data-tables-en.xlsx
- StatCan 17-10-0005-01: https://www150.statcan.gc.ca/n1/tbl/csv/17100005-eng.zip
- CIHI wait time definitions: https://www.cihi.ca/en/wait-time-metadata

CIHI's listing describes the 2008–2025 file as covering "2 procedures: hip replacement and knee replacement." That only applies to the regional data. Table 1 has all 14 indicators at the national and provincial levels.

## CIHI workbook layout

- 5 sheets: **Table 1** (the data), **Table 2** (exceptions by province, procedure and year), plus Instructions, Methodology notes and Contact information.
- Table 1 is already in long format: one row per reporting level × province × region × indicator × metric × data year.
- Raw read: 20,509 rows × 11 columns. After cleaning: 20,500 data rows × 8 columns.

## CIHI quirks and how the pipeline handles them

| # | Found | Why it matters | Pipeline handling (Stage 3) |
|---|---|---|---|
| 1 | Row 1 of Table 1 is a title; column names are on row 2. | Reading from row 1 gives wrong column names. | Read with `header=1`. |
| 2 | Three empty columns, "Unnamed: 8" to "Unnamed: 10", left over from Excel formatting. | Junk columns in the load. | Keep only the 8 named columns. |
| 3 | The last ~9 rows are notes (definitions, abbreviations, "End of worksheet") sitting in the Reporting level column. | They would load as fake data rows. | Keep only rows where Reporting level is National, Provincial or Regional. Validation fails if any other value appears. |
| 4 | Indicator result is text; 4,292 rows say `n/a`, which the notes define as "no data available." | 0 would claim a zero-day wait or zero procedures and pull averages down. | `n/a` → NULL, never 0. Every other value must convert to a number, or the run fails. |
| 5 | Data year mixes three period types: plain year = April–September; `FY` = fiscal year, April–March; `Q3Q4` = October–March. FY and Q3Q4 exist for 2019–2024, so e.g. 2020 appears three times. | Mixing 6-month and 12-month periods makes trends meaningless. | Split into `year` (integer) and `period_type` (`apr_sep`, `fy`, `q3q4`). Trend views use `apr_sep` only. Keep all rows in the database. |
| 6 | Units differ: Days, Hours, Number of cases, Proportion. Hip fracture repair waits are in **hours**. | Hours and days can't share an axis. | Keep the unit on every row; never compare waits across units. |
| 7 | "Proportion" values run 4 to 100, so they are percents, not 0–1 proportions. | Mislabelled unit; a validation range of 0–1 would fail. | Store as a percent; validate 0 ≤ value ≤ 100. |
| 8 | Metric names are lower case in the 2025 release ("50th percentile") but capitalized in the 2024 release ("50th Percentile"). | Joins and filters break on case. | Standardize metric names in the transform. |
| 9 | No duplicates on the key (Reporting level, Province, Region, Indicator, Metric, Data year): 20,500 rows, 0 duplicates. | This is the natural key for the upsert. | Validation fails the run if a duplicate key appears. |
| 10 | Procedure histories start in different years for BC: hip, knee and cataract complete 2008–2025; radiation therapy partial 2008–2010; hip fracture repair from 2009 with no FY/Q3Q4 values; 5 cancer surgeries from 2013; CT and MRI from 2018; CABG missing 2009. | "Since 2008" isn't true for every procedure. | Cross-procedure comparisons use a shared time window; each chart states its years. |
| 11 | CIHI's methodology notes list benchmarks for hip, knee, hip fracture repair, radiation therapy and cataract surgery. CABG also has a "% meeting benchmark" metric, but only 33 non-missing values. Cancer surgeries, CT and MRI have none. | "Furthest from benchmark" only applies to the five benchmarked procedures. | Benchmark views use the five; CABG's sparse values are left out and the reason noted. |
| 12 | Regional data covers hip and knee only, April–September 2014–2025. BC has all 5 health authorities (Interior, Fraser, Vancouver Coastal, Island, Northern), with no missing values. | Allows an Interior Health vs rest-of-BC view for hip and knee only. | Region dimension; regional views limited to hip and knee. |
| 13 | Table 2 lists 70 caveats for BC: retroactive updates (e.g. "In 2023, volumes and wait times were updated for 2018 to 2021") and definition differences (e.g. BC's CT and MRI exclude inpatients and external referrals). | CT and MRI aren't like-for-like across provinces. | Load Table 2 as a lookup; show caveats on the dashboard notes page. |
| 14 | 18,604 rows appear in both releases; 274 differ: 217 rounding only (2024 release rounded to whole numbers), 6 changed between `n/a` and a value, 51 real revisions (27 in BC, mostly 2024 volumes revised upward, e.g. BC breast cancer surgery 2,421 → 2,581). | CIHI revises past data. Mixing releases would mix old and new numbers. | Load one release only (the latest). The upsert updates existing rows, not just inserts. The run log records which release was loaded. Separately, a one-off comparison of the 51 real revisions (2024 vs 2025 release) goes in the analysis, to show how much CIHI's recent numbers move after publication. |

## Statistics Canada quirks

| # | Found | Why it matters | Pipeline handling |
|---|---|---|---|
| 15 | 308,448 rows × 16 columns, 1971–2026, every gender and age group. | Only a small slice is needed. | Keep Gender = "Total - gender", Age group = "All ages", the 10 provinces + Canada, 2008–2025. |
| 16 | July 1 estimates. | July 1 is the midpoint of CIHI's April–September period, so it's the right denominator. This works only because trend and rate views use `apr_sep` rows (see #5). For `fy` (April–March) rows, July 1 is a quarter of the way in, not the midpoint. | Join on province and year. Per-100,000 rates are computed for `apr_sep` rows only. |
| 17 | Province names match CIHI's exactly. | No name mapping needed. | Validation fails if a CIHI province has no population match. |
| 18 | StatCan includes the territories and has extra geographies (Yukon, Northwest Territories, Nunavut, and "Northwest Territories including Nunavut"); CIHI has the 10 provinces and Canada only. | A Canada per-capita rate could use the wrong denominator. | See open question 1. |
| 19 | STATUS column uses `..` for "not available" (4,914 rows, none in the slice used). | Same risk as CIHI's `n/a`. | `..` → NULL; validation checks the slice has no missing population. |

## Open questions

1. Does CIHI's "Canada" total include the territories? If not, use the sum of the 10 provinces as the national population for per-100,000 rates. (Check the wait time metadata.)
2. There are two hip fracture indicators ("Hip Fracture Repair" and "Hip Fracture Repair/Emergency and Inpatient"). Which one matches the benchmark definition? What we know so far:
   - Both have the same four metrics, including "% meeting benchmark".
   - "Hip Fracture Repair" covers 9 provinces plus Canada, 2009–2025 (no Quebec; Newfoundland and Labrador from 2011, PEI from 2010).
   - "Emergency and Inpatient" covers only 4 provinces (Alberta, Newfoundland and Labrador, Ontario, PEI), with no BC and no Canada total.
   - Table 2 has rows for both indicators for 2019–2025, but all say "n/a" (no caveats).
   - So BC analysis uses "Hip Fracture Repair". Still to confirm from CIHI's Methodology Notes slide deck (PPTX) and wait time metadata: that the benchmark is defined on this indicator.
