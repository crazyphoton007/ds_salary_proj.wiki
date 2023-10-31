# Separate function to calculate common summary
calculate_summary <- function(df, group_var) {
  df[, c('yld_adv', 'win_rate', 'data_points', 'comparisons_won', 'num_of_locations', 'check_yield') := 
       list(mean(Yield_Diff, na.rm = TRUE), 
            sum(Win_Lose) / length(Win_Lose) * 100,
            .N, 
            sum(Win_Lose),
            length(unique(BR_FIELD_NAME)),
            mean(YIELD_H)), by = group_var]
  
  # Generate comp_grp based on num_of_locations
  df <- df %>% mutate(comp_grp = cut(num_of_locations, breaks = c(5, 11, 26, 51, 100, 999999999), 
                                    include.lowest = TRUE, labels = c(1, 2, 3, 4, 5)))
  
  return(df)
}

generate_summary_tables <- function(.df, age = FALSE) {
  .df$Prod_RM_Group <- gsub("'", "", .df$Prod_RM_Group)
  .df.yld <- data.table(.df %>% filter(Yld_Diff_Less15_flag == TRUE))
  
  .df.total <- list("Total", mean(.df.yld$Yield_Diff), 
                   sum(.df.yld$Win_Lose) / length(.df.yld$Win_Lose) * 100,
                   length(.df.yld$Yield_Diff), sum(.df.yld$Win_Lose), length(unique(.df.yld$BR_FIELD_NAME)),
                   mean(.df.yld$YIELD_H))
  
  # Using the calculate_summary function for REGION_NAME, Prod_RM_Group and PROJECTED_AGE
  .df.sls <- calculate_summary(.df.yld, 'REGION_NAME')
  .df.sls <- rbind(unique(.df.sls[, .(REGION_NAME, yld_adv, win_rate, data_points, comparisons_won, num_of_locations, check_yield)]), .df.total)
  
  .df.mat <- calculate_summary(.df.yld, 'Prod_RM_Group')
  .df.mat <- rbind(unique(.df.mat[, .(Prod_RM_Group, yld_adv, win_rate, data_points, comparisons_won, num_of_locations, check_yield)]), .df.total)
  
  if (age) {
    .df.age <- calculate_summary(.df.yld, 'PROJECTED_AGE')
    .df.age <- .df.age[PROJECTED_AGE %in% c(0, 1, 2, 3, 4, 5)]
    .df.age <- unique(.df.age[, .(PROJECTED_AGE, yld_adv, win_rate, data_points, comparisons_won, num_of_locations, check_yield)])
    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }
  
  return(list("region" = .df.sls, "RM" = .df.mat))
} 

summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = TRUE)
summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist.previous)
