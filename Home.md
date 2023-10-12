generate_summary_tables_moisture <- function(.df, by) {
  
  # Calculate summary statistics and assign them to new columns in the data frame
  .df[, c('yld_adv_sls', 'win_rate_sls', 'data_points', 'moisture_adv_sls', 'num_of_locations', 'check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose) / .N * 100, 
              .N,
              mean(MST_Diff, na.rm = TRUE),
              uniqueN(BR_FIELD_NAME),
              mean(YIELD_H)),
       by = by]
  
  # Filter out rows where 'by' column has NA values
  .df <- .df[!is.na(get(by)), ]
  
  # Define the columns to select for the summary table
  sel_cols <- c(by, 'yld_adv_sls', 'win_rate_sls', 'data_points', 'moisture_adv_sls', 'num_of_locations', 'check_yield')
  
  # Create a unique summary table based on selected columns and perform some post-processing
  .df.rm <- unique(.df[, ..sel_cols])
  .df.rm[[by]] <- factor(.df.rm[[by]])
  .df.rm[, c("yld_adv_sls", "win_rate_sls", "moisture_adv_sls", "check_yield") := 
             lapply(.SD, round, 1), .SDcols = c("yld_adv_sls", "win_rate_sls", "moisture_adv_sls", "check_yield")]
  
  # Filter by number of locations and categorize them
  .df.rm <- .df.rm[num_of_locations > 10]
  .df.rm[, comp_grp := cut(num_of_locations,
                           breaks = c(11, 26, 51, 100, Inf),
                           include.lowest = TRUE, 
                           labels = c(1, 2, 3, 4))]
}
