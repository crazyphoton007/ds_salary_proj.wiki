generate_year_summary_tables_moisture <- function(dataframe) {
  
  # Filter the dataframe based on the PROJECTED_AGE_H column values
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  
  # Calculate summary statistics and assign them to new columns
  dataframe_yr01[, c('yld_delta', 'win_rate_sls', 'data_points', 'moisture_adv_sls', 'num_of_locations', 'check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose) / .N * 100, 
              .N,
              mean(MST_Diff, na.rm = TRUE),
              uniqueN(BR_FIELD_NAME),
              mean(YIELD_H)),
         by = c('Prod_RM_Group', 'PROJECTED_AGE_H')]
  
  # Create a unique summary table based on selected columns
  cols_to_select <- c('Prod_RM_Group', 'PROJECTED_AGE_H', 'yld_delta', 'win_rate_sls', 'data_points', 'moisture_adv_sls', 'num_of_locations', 'check_yield')
  dataframe_yr01 <- unique(dataframe_yr01[, ..cols_to_select])
  
  # Post-process the dataframe
  dataframe_yr01[, Prod_RM_Group := factor(Prod_RM_Group)]
  dataframe_yr01[, c("yld_delta", "win_rate_sls", "moisture_adv_sls", "check_yield") := 
             lapply(.SD, round, 1), .SDcols = c("yld_delta", "win_rate_sls", "moisture_adv_sls", "check_yield")]
  
  # Filter by number of locations and categorize them
  dataframe_yr01 <- dataframe_yr01[num_of_locations > 10]
  dataframe_yr01[, comp_grp := cut(num_of_locations,
                                   breaks = c(11, 26, 51, 100, Inf),
                                   include.lowest = TRUE, 
                                   labels = c(1, 2, 3, 4))]
}
