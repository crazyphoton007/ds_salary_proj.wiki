generate_summary_tables <- function(.df, by) {
  
  # Compute required columns and filter out NA rows based on 'by' column
  .df.rm <- .df[!is.na(.df[[by]]), ]
    [, c('yld_adv_sls', 'win_rate_sls', 'data_points', 'comparisons_won', 'num_of_locations', 'check_yield') := 
         list(
           mean(Yield_Diff, na.rm = TRUE), 
           sum(Win_Lose) / .N * 100,
           .N,
           sum(Win_Lose),
           uniqueN(BR_FIELD_NAME),
           mean(YIELD_H)
         ), by = by]
    # Filter to keep only unique rows based on selected columns
    [unique(.SD, by = c(by, 'yld_adv_sls', 'win_rate_sls', 'data_points', 'comparisons_won', 'num_of_locations', 'check_yield'))]
    # Convert 'by' column to factor and round some columns
    [, (by) := as.factor(get(by))]
    [, `:=`(
      yld_adv_sls = round(yld_adv_sls, 1),
      win_rate_sls = round(win_rate_sls, 1),
      check_yield = round(check_yield, 1)
    )]
    # Add comp_grp column
    [num_of_locations > 10, comp_grp := cut(num_of_locations, breaks = c(11, 26, 51, 100, Inf), labels = c(1, 2, 3, 4), include.lowest = TRUE)]
  
  return(.df.rm)
}
