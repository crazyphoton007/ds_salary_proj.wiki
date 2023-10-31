library(dplyr)
library(data.table)

# Define the compute_summary function
compute_summary <- function(df, group_var, suffix) {
  vars <- paste0(c('yld_adv', 'win_rate', 'data_points', 'comparisons_won', 'num_of_locations', 'check_yield'), '_', suffix)
  df[, (vars) := list(mean(Yield_Diff, na.rm = TRUE), 
                      sum(Win_Lose)/length(Win_Lose)*100,
                      length(Yield_Diff),
                      sum(Win_Lose),
                      length(unique(BR_FIELD_NAME)),
                      mean(YIELD_H)),
     by = group_var]
  return(df)
}

generate_summary_tables <- function(.df, age = FALSE) {
  .df$Prod_RM_Group <- gsub("'","",.df$Prod_RM_Group)
  .df.yld <- data.table(.df %>% filter(Yld_Diff_Less15_flag == T))
  .df.total <- list("Total",mean(.df.yld$Yield_Diff),(sum(.df.yld$Win_Lose)/length(.df.yld$Win_Lose)*100),
                 length(.df.yld$Yield_Diff),sum(.df.yld$Win_Lose),length(unique(.df.yld$BR_FIELD_NAME)),
                 mean(.df.yld$YIELD_H))

  .df.yld <- compute_summary(.df.yld, 'REGION_NAME', 'sls')
  .df.sls <- unique(.df.yld[, list(REGION_NAME, yld_adv_sls, win_rate_sls, data_points_sls, comparisons_won_sls, num_of_locations_sls, check_yield_sls)])
  .df.sls <- rbind(.df.sls,.df.total)

  .df.yld <- compute_summary(.df.yld, 'Prod_RM_Group', 'mat')
  .df.mat <- unique(.df.yld[, list(Prod_RM_Group, yld_adv_mat, win_rate_mat, data_points_mat, comparisons_won_mat, num_of_locations_mat, check_yield_mat)])
  .df.mat <- rbind(.df.mat,.df.total)

  if (age) {
    .df.yld <- compute_summary(.df.yld, 'PROJECTED_AGE', 'age')
    .df.age <- unique(.df.yld[, list(PROJECTED_AGE, yld_adv_age, win_rate_age, data_points_age, comparisons_won_age, num_of_locations_age, check_yield_age)])
    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }

  return(list("region" = .df.sls, "RM" = .df.mat))
} 

# Testing the function with your provided datasets
summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = T)
summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist.previous)
