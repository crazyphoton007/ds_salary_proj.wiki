# Helper function to compute the summary statistics
calculate_summary <- function(data, group_var) {
  result <- data[, .(
    yld_adv = mean(Yield_Diff, na.rm = TRUE),
    win_rate = sum(Win_Lose) / .N * 100,
    data_points = .N,
    comparisons_won = sum(Win_Lose),
    num_of_locations = uniqueN(BR_FIELD_NAME),
    check_yield = mean(YIELD_H)
  ), by = group_var]
  
  total_summary <- data.table(
    group = "Total",
    yld_adv = mean(data$Yield_Diff),
    win_rate = sum(data$Win_Lose) / .N * 100,
    data_points = .N,
    comparisons_won = sum(data$Win_Lose), 
    num_of_locations = uniqueN(data$BR_FIELD_NAME), 
    check_yield = mean(data$YIELD_H)
  )
  
  # Rename the 'group' column to the correct group_var
  setnames(total_summary, old = "group", new = group_var)
  
  result <- rbind(result, total_summary, fill = TRUE)
  result[num_of_locations >= 5, comp_grp := cut(num_of_locations, breaks=c(5,11,26,51,100,999999999), include.lowest = T, labels = c(1,2,3,4,5))]
  
  return(result)
}

# Main function to generate summary tables
generate_summary_tables <- function(.df, age = FALSE) {
  # Preprocessing
  .df$Prod_RM_Group <- gsub("'","",.df$Prod_RM_Group)
  yld_df <- .df[Yld_Diff_Less15_flag == TRUE]
  
  # Compute summary statistics for different grouping variables
  sls_summary <- calculate_summary(yld_df, "REGION_NAME")
  mat_summary <- calculate_summary(yld_df, "Prod_RM_Group")
  
  # Age-specific calculations
  if (age) {
    age_df <- yld_df[PROJECTED_AGE %in% c(0,1,2,3,4,5)]
    age_summary <- calculate_summary(age_df, "PROJECTED_AGE")
    return(list("region" = sls_summary, "RM" = mat_summary, "age" = age_summary))
  }
  return(list("region" = sls_summary, "RM" = mat_summary))
}

# Testing the function
summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = TRUE)
summary_tables_asgrow_syngenta_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.syngenta.rrxtendFlex.enlist.previous)
