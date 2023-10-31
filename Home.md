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
  
  total_summary <- data.table(
    (!!group_var) = "Total", 
    yld_adv = mean(data$Yield_Diff),
    win_rate = sum(data$Win_Lose) / .N * 100,
    data_points = .N,
    comparisons_won = sum(data$Win_Lose), 
    num_of_locations = uniqueN(data$BR_FIELD_NAME), 
    check_yield = mean(data$YIELD_H)
  )
  
  result <- rbind(result, total_summary, fill = TRUE)
  result[num_of_locations >= 5, comp_grp := cut(num_of_locations, breaks=c(5,11,26,51,100,999999999), include.lowest = T, labels = c(1,2,3,4,5))]
  
  return(result)
}
