# College Scorecard data for the ANOP 330 final project

`college_scorecard_selected_columns.csv` contains 14 columns from the U.S. Department of Education's College Scorecard file **Most-Recent-Cohorts-Institution.csv** (Most Recent Institution-Level Data, release dated November 2, 2026; downloaded November 30, 2026).

- All 6,272 institutions are included.
- Values are copied exactly as published, including the text codes `NULL`, `PrivacySuppressed` and `PS`.
- The full official file has 3,379 columns (about 100 MB). Only the columns this project uses were kept so the data can be read directly in Google Colab.

Columns: `INSTNM`, `STABBR`, `PREDDEG`, `ADM_RATE`, `UGDS`, `COSTT4_A`, `PCTPELL`, `AVGFACSAL`, `STUFACR`, `PPTUG_EF`, `UG25ABV`, `SAT_AVG`, `TUITIONFEE_IN`, `MD_EARN_WNE_P10`.

Source: https://collegescorecard.ed.gov/data/

Project app: https://college-earnings-predictor.streamlit.app
