# Data dictionary

What each column in the raw sources means. The clean tables (staging and core) get their own section here once they're built in Stages 3 and 4. Quirks and cleaning decisions are in `data_notes.md`.

## CIHI, Table 1: wait times (`data/raw/cihi_wait_times_2008_2025.xlsx`, sheet "Table 1")

One row per reporting level × province × region × indicator × metric × data year. Column names are on row 2 of the sheet. 20,500 data rows.

| Column | Type in file | Meaning | Values / example |
|---|---|---|---|
| Reporting level | text | Geographic level of the row | National, Provincial, Regional |
| Province | text | Province, or "Canada" for national rows | British Columbia; Canada |
| Region | text | Health region for regional rows (all 10 provinces have them, from 1 region in PEI to 18 in Quebec); "n/a" for national and provincial rows | Interior Health; Calgary Zone; n/a |
| Indicator | text | The procedure being measured (14 in total) | Hip Replacement, Knee Replacement, Cataract Surgery, Radiation Therapy, Hip Fracture Repair, Hip Fracture Repair/Emergency and Inpatient, CABG, CT Scan, MRI Scan, Bladder / Breast / Colorectal / Lung / Prostate Cancer Surgery |
| Metric | text | What is measured for that procedure | 50th percentile (median wait), 90th percentile (wait that 9 in 10 patients are within), Volume (procedures done), % meeting benchmark (share treated within the benchmark time) |
| Data year | text | Year and period. A plain year means April–September; "FY" means the fiscal year April–March; "Q3Q4" means October–March | 2024; 2024FY; 2024Q3Q4 |
| Unit of measurement | text | Unit of Indicator result | Days, Hours (hip fracture repair waits), Number of cases (volumes), Proportion (actually a 0–100 percent) |
| Indicator result | text | The value; "n/a" means no data available | 7 (Alberta CABG median, 2008, days); 82.6603375527426 (Canada hip replacement median, 2010, days); n/a |

**Natural key:** Reporting level + Province + Region + Indicator + Metric + Data year (no duplicates in the file).

## CIHI, Table 2: exceptions (`data/raw/cihi_wait_times_2008_2025.xlsx`, sheet "Table 2")

One row per province × indicator × data year, 2019–2025. Caveats that affect how a value can be compared. Same layout traps as Table 1: a title on row 1, column names on row 2, and notes at the bottom (abbreviations, "End of worksheet"). 980 data rows; 489 have a caveat, the rest say "n/a".

| Column | Type in file | Meaning | Example |
|---|---|---|---|
| Province | text | The 10 provinces only; no "Canada" rows, so no caveats for national figures | British Columbia |
| Indicator | text | Procedure (same names as Table 1) | MRI Scan |
| Data year | text | Plain year only, 2019–2025; no "FY" or "Q3Q4" rows | 2024 |
| Exception | text | The caveat, or "n/a" if none | Excludes inpatients and external referrals. |

## Statistics Canada, Table 17-10-0005-01: population (`data/raw/statcan/17100005.csv`)

Population estimates on July 1, by age group and gender, Canada, provinces and territories, 1971–2026. 308,448 rows. Only the columns marked **used** are needed.

| Column | Used? | Meaning | Example |
|---|---|---|---|
| REF_DATE | **used** | Year of the July 1 estimate | 2024 |
| GEO | **used** | Geography; names match CIHI's Province column | British Columbia |
| Gender | **used** (filter) | Gender group; keep "Total - gender" | Total - gender, Men+, Women+ |
| Age group | **used** (filter) | Age group; keep "All ages" | All ages, 0 to 4 years, … |
| VALUE | **used** | Number of persons | 5,659,205 (BC, 2024) |
| STATUS | **used** (check) | Data quality flag; ".." means not available | blank; .. |
| UOM | check only | Unit of measure | Persons |
| SCALAR_FACTOR | check only | Multiplier applied to VALUE | units (no multiplier) |
| DGUID, UOM_ID, SCALAR_ID, VECTOR, COORDINATE, SYMBOL, TERMINATED, DECIMALS | not used | StatCan identifiers and formatting fields | — |
