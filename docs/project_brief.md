# Project brief: BC wait times for priority procedures

## Question
How long do BC patients wait for priority procedures compared with the other provinces and national benchmarks, how has that changed since 2008, and which procedures are lagging furthest behind their benchmarks?

## Audience
Surgical services planners and managers at BC health authorities (such as Interior Health) and the BC Ministry of Health.

## Decisions it supports
- Which procedures should get extra operating-room time or funding first.
- Whether BC's waits have recovered since COVID, or still need a recovery push.

## Key indicators
| Indicator | What it shows | Why a planner needs it |
|---|---|---|
| % meeting benchmark | Share of patients treated within the medically recommended time | Directly answers "which procedures are lagging behind" |
| Median wait (days) | The typical patient's wait: half wait less, half wait more | A fair summary that a few extreme cases can't pull up |
| 90th percentile wait (days) | 9 in 10 patients are treated within this many days | Shows how long the longest-waiting patients wait, which a median can hide |
| Procedures per 100,000 people | How much of each procedure a province performs for its population size | Makes provinces comparable, and shows whether shorter waits came with more or fewer procedures |

## Scope
- **In:** 14 CIHI priority-procedure indicators; BC, the other 9 provinces and Canada; April–September periods 2008–2025 (start years vary by procedure); BC's 5 health authorities for hip and knee replacement (2014–2025); population from Statistics Canada for per-100,000 rates.
- **Out:** emergency department waits, the territories, patient-level data, costs and staffing.

## Limitations
- **Aggregated data only.** Results are province or region totals per year. There's no information about individual patients, including how urgent or severe each case was.
- **No outcomes.** The data can't show whether longer waits harmed patients' health.
- **One slice of the patient journey.** The wait clock follows CIHI's definitions (to confirm in CIHI's definitions document). It likely doesn't include the wait to see a specialist before surgery is booked.
- **April–September only for trends.** Each year's main figure covers six months, not the full year.
- **Not always like-for-like.** Some provinces define procedures differently (e.g. BC's CT and MRI waits exclude inpatients and external referrals), and start years differ by procedure.
- **Recent years can change.** CIHI revises past figures in later releases (51 real revisions between the 2024 and 2025 releases, 27 of them in BC).
- **Associations, not causes.** The project describes patterns; it can't say why waits changed.

## Data sources
- CIHI, *Wait Times for Priority Procedures in Canada, 2008 to 2025 — Data Tables* (published Nov 26, 2026)
- Statistics Canada, Table 17-10-0005-01, *Population estimates on July 1, by age and gender*

Details and quirks: `data_notes.md` and `data_dictionary.md`.

## Deliverables
1. Python ETL pipeline: raw files → validated PostgreSQL tables, rerunnable with one command
2. PostgreSQL star schema and SQL views for each key indicator
3. Power BI dashboard: executive summary, trends, provincial comparison, procedure deep-dive, notes and limitations
4. README and a one-page management brief with findings and recommendations
