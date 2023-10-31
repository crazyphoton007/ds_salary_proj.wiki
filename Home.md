calculate_summary <- function(data, group_var) {
  
  result <- data[, .(
    yld_adv = mean(Yield_Diff, na.rm = TRUE),
    win_rate = sum(Win_Lose) / .N * 100,
    data_points = .N,
    comparisons_won = sum(Win_Lose),
    num_of_locations = uniqueN(BR_FIELD_NAME),
    check_yield = mean(YIELD_H)
  ), by = group_var]
  
  result[, `:=` (yld_adv = round(yld_adv, 1),
                 win_rate = round(win_rate, 1),
                 check_yield = round(check_yield, 1))]
  
  total_summary <- data.table(group_var = "Total", yld_adv = mean(data$Yield_Diff), 
                        win_rate = sum(data$Win_Lose) / .N * 100,
                        data_points = .N,
                        comparisons_won = sum(data$Win_Lose), 
                        num_of_locations = uniqueN(data$BR_FIELD_NAME), 
                        check_yield = mean(data$YIELD_H))
  
  result <- rbind(result, total_summary)
  result[num_of_locations >= 5, comp_grp := cut(num_of_locations, breaks=c(5,11,26,51,100,999999999), include.lowest = T, labels = c(1,2,3,4,5))]
  
  return(result)
}

generate_summary_tables <- function(.df, age = FALSE) {
  .df$Prod_RM_Group <- gsub("'","",.df$Prod_RM_Group)
  .df.yld <- data.table(.df %>% filter(Yld_Diff_Less15_flag == TRUE))
  
  .df.sls <- calculate_summary(.df.yld, 'REGION_NAME')
  .df.mat <- calculate_summary(.df.yld, 'Prod_RM_Group')
  
  result_list <- list("region" = .df.sls, "RM" = .df.mat)
  
  if (age) {
    .df.age <- calculate_summary(.df.yld, 'PROJECTED_AGE')
    .df.age <- .df.age[PROJECTED_AGE %in% c(0,1,2,3,4,5), ]
    result_list$age <- .df.age
  }
  
  return(result_list)
}

summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = TRUE)
summary_tables_asgrow_syngenta_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.syngenta.rrxtendFlex.enlist.previous)
