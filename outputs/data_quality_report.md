# Data quality report

These are the results of the 16 checks from the successful run that built the database in `data/`.
Errors would have stopped the run. Warnings are recorded for a person to look at.

| Check | Level | Result | Detail |
|---|---|---|---|
| `all_years_present_with_enough_rows` | error | pass | all 5 years present |
| `required_fields_not_null` | error | pass | ok |
| `no_duplicate_keys` | error | pass | ok |
| `valid_area_codes` | error | pass | ok |
| `valid_industry_codes` | error | pass | ok |
| `valid_ownership_codes` | error | pass | ok |
| `areas_inside_requested_states` | error | pass | ok |
| `years_inside_requested_range` | error | pass | ok |
| `suppressed_values_are_null_not_zero` | error | pass | ok |
| `no_negative_measures` | error | pass | ok |
| `annual_pay_matches_weekly_wage` | warn | pass | ok |
| `expected_county_counts_each_year` | warn | pass | county counts match expectations every year |
| `same_counties_in_every_year` | warn | pass | same counties appear in every year |
| `county_totals_agree_with_state_total` | warn | pass | all 15 state-years within 2% (worst gap 0.00%) |
| `sector_sum_not_above_county_total` | warn | pass | checked 805 county-years; none above the county total |
| `suppression_rate` | info | pass | 4,084 of 16,232 rows suppressed (25.2%) |

Rows in the database: 16,232. Rows where BLS hid the numbers: 4,084 (25.2%). Hidden values are stored as blank (NULL), never zero.

Rows read and kept from each source file:

| Year | Rows read | Rows kept |
|---|---|---|
| 2020 | 3,602,760 | 3,222 |
| 2021 | 3,631,807 | 3,227 |
| 2022 | 3,619,437 | 3,250 |
| 2023 | 3,650,651 | 3,278 |
| 2024 | 3,664,909 | 3,255 |
