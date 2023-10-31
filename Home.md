library(dplyr)
library(data.table)

# Define the compute_summary function
compute_summary <- function(df, group_var) {
  df[,c('yld_adv','win_rate','data_points','comparisons_won','num_of_locations','check_yield') := 
       list(mean(Yield_Diff, na.rm = TRUE), 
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

  .df.yld <- compute_summary(.df.yld, 'REGION_NAME')
  .df.sls <- unique(.df.yld[, list(REGION_NAME, yld_adv,win_rate, data_points,comparisons_won, num_of_locations, check_yield)])
  .df.sls <- rbind(.df.sls,.df.total)

  .df.yld <- compute_summary(.df.yld, 'Prod_RM_Group')
  .df.mat <- unique(.df.yld[,list(Prod_RM_Group, yld_adv,win_rate, data_points,comparisons_won, num_of_locations,check_yield)])
  .df.mat <- rbind(.df.mat,.df.total)

  if (age) {
    .df.yld <- compute_summary(.df.yld, 'PROJECTED_AGE')
    .df.age <- unique(.df.yld[,list(PROJECTED_AGE, yld_adv,win_rate, data_points,comparisons_won, num_of_locations,check_yield)])
    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }

  return(list("region" = .df.sls, "RM" = .df.mat))
} 

# Testing the function with your provided datasets
summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = T)
summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous <- generate_summary_tables(df
