## CA_ODS




## annie

- Children in Out-of-Home Care (Count)
```
CALL test_annie.sp_ooh_pit_counts( '2000-01-01,2025-01-01'
 	, '0'		# age_grouping
	, '0'		# ethnicity
	, '0'		# gender
	, '0'		# init_cd_plcm_setng
	, '0'		# long_cd_plcm_setng
	, '0'		# county
	, '0'		# bin_los
	, '0'		# bin_placement
	, '0'		# bin_ihs_svc
	, '0'		# reporter
	, '0'		# access_type
	, '0'		# allegation
	, '0'		# finding
	, '0'		# bin_dep
);
```

- Children in Out-of-Home Care (Rate)
- Entering Out-of-Home Care (Count) | sp_ooh_flow_entries_counts | poc1ab_entries
- Entering Out-of-Home Care (Rate) | sp_ooh_flow_entries_rates | poc1ab_entries
- Investigations & Assessments (Count) | sp_ia_trends_counts | poc2ab
- Investigations & Assessments (Rate) | sp_ia_trends_rates | poc2ab
- Permanency Counts | sp_ooh_flow_exits | poc1ab_exits
- Permanency Outcomes (Cohort) | sp_ooh_outcomes | outcomes
- Placements in Family Settings | sp_ooh_wb_familysettings | pbcw3
- Re-Entering Out-of-Home Care | sp_ooh_reentry | pbcp5
- Screened-In Re-Reports | sp_ia_safety | pbcs2
- Siblings Placed Together (By Number of Siblings)

