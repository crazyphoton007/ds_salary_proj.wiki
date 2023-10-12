generate_summary_tables <- function(.df, by) {
  
  # Compute required columns
  .df[, c('yld_adv_sls', 'win_rate_sls', 'data_points', 'comparisons_won', 'num_of_locations', 'check_yield') := 
         list(
           mean(Yield_Diff, na.rm = TRUE), 
           sum(Win_Lose) / .N * 100,
           .N,
           sum(Win_Lose),
           uniqueN(BR_FIELD_NAME),
           mean(YIELD_H)
         ), by = by]
  
  # Filter out NA rows based on 'by' column
  .df <- .df[!is.na(.df[[by]]), ]
  
  # Keep only unique rows based on selected columns
  sel_cols <- c(by, 'yld_adv_sls', 'win_rate_sls', 'data_points', 'comparisons_won', 'num_of_locations', 'check_yield')
  .df.rm <- unique(.df, by = sel_cols)
  
  # Convert 'by' column to factor and round some columns
  .df.rm[[by]] <- as.factor(.df.rm[[by]])
  .df.rm[, `:=`(
      yld_adv_sls = round(yld_adv_sls, 1),
      win_rate_sls = round(win_rate_sls, 1),
      check_yield = round(check_yield, 1)
  )]
  
  # Add comp_grp column for rows where num_of_locations > 10
  .df.rm[num_of_locations > 10, comp_grp := cut(num_of_locations, breaks = c(11, 26, 51, 100, Inf), labels = c(1, 2, 3, 4), include.lowest = TRUE)]
  
  return(.df.rm)
}
