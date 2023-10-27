Quitting from lines 756-763 (Integrated_Dynamic_Soybean_Commercial_Report.Rmd) 
Error in sls_table(df_current_year$region, current_year) :
promise already under evaluation: recursive default argument reference or earlier problems?

tables <- region_rm_age_tables(df_current_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous, years_display = 2)


region_rm_age_tables <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year = current_year, previous_year = current_year-1, three_years = paste0(current_year-3, "-", current_year), years_display = 2) 
  {
  if (years_display == 3) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  region_three_years = sls_table(df_three_years$region, three_years),
  rm_three_years = mat_table(df_three_years$RM, three_years),
  age_current = age_table(df_current_year$age))
  }
  else if (years_display == 2) {
    list(region_current = sls_table(df_current_year$region, current_year),
  rm_current = mat_table(df_current_year$RM, current_year),
  region_previous = sls_table(df_previous_year$region, previous_year),
  rm_previous = mat_table(df_previous_year$RM, previous_year),
  age_current = age_table(df_current_year$age))
  } else if (years_display == 1) {
    list(
      region_current = sls_table(df_current_year$region, current_year),
      rm_current = mat_table(df_current_year$RM, current_year),
      age_current = age_table(df_current_year$age)
    )
  } else {
    stop("years_display must be in 1 or 2 or 3")
  }
  }