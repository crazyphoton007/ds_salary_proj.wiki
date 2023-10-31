calculate_summary <- function(data, group_var) {
  data[, c('yld_adv','win_rate','data_points','comparisons_won','num_of_locations','check_yield') := 
       list(mean(Yield_Diff, na.rm = TRUE), 
            sum(Win_Lose)/length(Win_Lose)*100,
            .N,
            sum(Win_Lose),
            uniqueN(BR_FIELD_NAME),
            mean(YIELD_H)),
       by = group_var]
  
  data_summary <- unique(data[, list(group_var, yld_adv, win_rate, data_points, comparisons_won, num_of_locations, check_yield)])
  
  data_summary[, `:=` (yld_adv = round(yld_adv,1),
                       win_rate = round(win_rate,1),
                       check_yield = round(check_yield,1))]
  
  total_summary <- list("Total", mean(data$Yield_Diff), 
                        (sum(data$Win_Lose)/length(data$Win_Lose)*100),
                        length(data$Yield_Diff), sum(data$Win_Lose), 
                        length(unique(data$BR_FIELD_NAME)), mean(data$YIELD_H))
  
  data_summary <- rbind(data_summary, total_summary)
  data_summary <- data_summary[data_summary[, num_of_locations, with=FALSE] >= 5,]
  data_summary[, comp_grp := cut(data_summary[, num_of_locations, with=FALSE], breaks=c(5,11,26,51,100,999999999), include.lowest = T, labels = c(1,2,3,4,5))]
  
  return(data_summary)
}

generate_summary_tables <- function(.df, age = FALSE) {
  .df$Prod_RM_Group <- gsub("'","",.df$Prod_RM_Group)
  .df.yld <- data.table(.df %>% filter(Yld_Diff_Less15_flag == TRUE))
  
  .df.sls <- calculate_summary(.df.yld, 'REGION_NAME')
  .df.mat <- calculate_summary(.df.yld, 'Prod_RM_Group')
  
  result_list <- list("region" = .df.sls, "RM" = .df.mat)
  
  if (age) {
    .df.age <- calculate_summary(.df.yld, 'PROJECTED_AGE')
    .df.age <- .df.age[PROJECTED_AGE %in% c(0,1,2,3,4,5)]
    result_list$age <- .df.age
  }
  
  return(result_list)
}