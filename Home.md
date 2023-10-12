generate_summary_tables <- function(.df, by) {
  
  # Calculate the summary columns and add them to the data frame
  .df[,c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose) / .N * 100, 
              .N,
              sum(Win_Lose),
              uniqueN(BR_FIELD_NAME),
              mean(YIELD_H)),
          by = by]
  
  # Filter rows where 'by' column is not NA
  .df <- .df[!is.na(get(by)), ]
  
  # Define the selected columns
  sel_cols <- c(by, 'yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield')
  
  # Create a unique summary table and round the values
  .df.rm <- unique(.df[, ..sel_cols])
  .df.rm[[by]] <- factor(.df.rm[[by]])
  .df.rm[, c("yld_adv_sls", "win_rate_sls", "check_yield") := 
         lapply(.SD, round, 1), .SDcols = c("yld_adv_sls", "win_rate_sls", "check_yield")]
  
  # Filter locations with more than 10 data points and categorize them
  .df.rm <- .df.rm[num_of_locations > 10]
  .df.rm[, comp_grp := cut(num_of_locations,
                           breaks = c(11, 26, 51, 100, Inf),
                           include.lowest = TRUE, 
                           labels = c(1, 2, 3, 4))]
  
  invisible(NULL) # Ensure the function doesn't return anything
}
