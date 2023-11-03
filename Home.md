generate_summary_tables_moisture <- function(.df, by) {
  
  # Calculating summary statistics
  .df[, c('yld_adv_sls', 'win_rate_sls', 'data_points', 'moisture_adv_sls', 'num_of_locations', 'check_yield') :=
         list(mean(Yield_Diff, na.rm = TRUE),
              sum(Win_Lose, na.rm = TRUE) / .N * 100,
              .N, mean(MST_Diff, na.rm = TRUE), length(unique(BR_FIELD_NAME)), mean(YIELD_H, na.rm = TRUE)),
          by = by]
 
  # Filtering out rows with NA in the grouping column
  .df <- .df[!is.na(.df[[by]]), ]
  
  # Selecting columns, making them unique, and converting the grouping column to factor
  sel_cols <- c(by, 'yld_adv_sls', 'win_rate_sls', 'data_points', 'moisture_adv_sls', 'num_of_locations', 'check_yield')
  .df <- unique(.df[, ..sel_cols])
  .df[[by]] <- as.factor(.df[[by]])
  
  # Rounding columns to one decimal place
  .df[, c('yld_adv_sls', 'win_rate_sls', 'moisture_adv_sls', 'check_yield') := lapply(.SD, round, 1), .SDcols = c('yld_adv_sls', 'win_rate_sls', 'moisture_adv_sls', 'check_yield')]
  
  # Filtering and creating the 'comp_grp' column using data.table syntax
  .df[num_of_locations > 10, comp_grp := cut(num_of_locations, breaks = c(11, 26, 51, 100, 999999999), include.lowest = TRUE, labels = c(1, 2, 3, 4))]
  
  return(.df)
}
