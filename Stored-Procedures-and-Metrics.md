There are a total of 46 procedures involved in transforming base DCYF data into our final metrics, excluding helper procedures, functions, and the measures themselves. There are a total of 14 metrics, some of which are not being used on the final site. Each metric has a group of tables to help quickly pull together results based on a number of different parameters.

Groups of tables begins with a `prtl_` type table, and there are 3 cache tables built on that table: `cache_qry_param_`, `cache_---_params`, and `cache_---_aggr`.

For example, the sp_ia_trends_counts measure requires data from poc2ab, so the corresponding tables would be named the following:

- `prtl_poc2ab`
- `cache_poc2ab_aggr`
- `cache_poc2ab_params`
- `cache_qry_param_poc2ab`

Here is a table of all the measures and their corresponding groups of tables:

| measure | procedure name | corresponding tables |
| ------- | ---------- | -------------------- |
| Children in Out-of-Home Care (Count) | sp_ooh_pit_counts | poc1ab |
| Children in Out-of-Home Care (Rate) | sp_ooh_pit_rates | poc1ab |
| Entering Out-of-Home Care (Count) | sp_ooh_flow_entries_counts | poc1ab_entries |
| Entering Out-of-Home Care (Rate) | sp_ooh_flow_entries_rates | poc1ab_entries |
| Investigations & Assessments (Count) | sp_ia_trends_counts | poc2ab |
| Investigations & Assessments (Rate) | sp_ia_trends_rates | poc2ab |
| Permanency Counts | sp_ooh_flow_exits | poc1ab_exits |
| Permanency Outcomes (Cohort) | sp_ooh_outcomes | outcomes |
| Placements in Family Settings | sp_ooh_wb_familysettings | pbcw3 |
| Re-Entering Out-of-Home Care | sp_ooh_reentry | pbcp5 |
| Screened-In Re-Reports | sp_ia_safety | pbcs2 |
| Siblings Placed Together (By Number of Siblings) | sp_ooh_wb_siblings_pvt | pbcw4 |
| -- | sp_ihs_safety (deprecated) | poc3ab |
| -- | sp_ihs_trends_counts (deprecated) | poc3ab |
| -- | sp_refresh_table_p_lop_1 (deprecated) | -- |
| -- | sp_refresh_table_p_los_2 (deprecated) | -- |
| -- | sp_refresh_table_p_los_3 (deprecated) | -- |

[This airtable](https://airtable.com/app9VOYq621FXlqoE/tblwvAvxrf95oLQ9o/viw37xru1lfzexBRM?blocks=hide) helps keep track of progress to build these tables and measures.
