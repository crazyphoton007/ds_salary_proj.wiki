library(data.table)

generate_summary_tables <- function(.df, age = FALSE) {
  setDT(.df)
  .df[, Prod_RM_Group := gsub("'","", Prod_RM_Group)]
  
  .df.yld <- .df[Yld_Diff_Less15_flag == TRUE]
  
  .df.total <- list("Total",
                    mean(.df.yld$Yield_Diff, na.rm = TRUE),
                    (sum(.df.yld$Win_Lose, na.rm = TRUE)/.N*100),
                    .N,
                    sum(.df.yld$Win_Lose, na.rm = TRUE),
                    uniqueN(.df.yld$BR_FIELD_NAME),
                    mean(.df.yld$YIELD_H, na.rm = TRUE))
  
  .df.yld[, `:=`(yld_adv_sls = mean(Yield_Diff, na.rm = TRUE), 
                 win_rate_sls = sum(Win_Lose, na.rm = TRUE)/.N*100,
                 data_points = .N,
                 comparisons_won = sum(Win_Lose, na.rm = TRUE),
                 num_of_locations = uniqueN(BR_FIELD_NAME),
                 check_yield = mean(YIELD_H, na.rm = TRUE)), by = .(REGION_NAME)]
  
  .df.sls <- unique(.df.yld[, .(REGION_NAME, yld_adv_sls, win_rate_sls, data_points, comparisons_won, num_of_locations, check_yield)])
  .df.sls <- rbindlist(list(.df.sls, .df.total), fill = TRUE)
  .df.sls[, `:=`(yld_adv_sls = round(yld_adv_sls, 1), 
                 win_rate_sls = round(win_rate_sls, 1), 
                 check_yield = round(check_yield, 1))]
  .df.sls <- .df.sls[num_of_locations >= 5, comp_grp := cut(num_of_locations, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5))]
  
  .df.yld[, `:=`(yld_adv_mat = mean(Yield_Diff, na.rm = TRUE), 
                 win_rate_mat = sum(Win_Lose, na.rm = TRUE)/.N*100,
                 data_points_mat = .N,
                 comparisons_won_mat = sum(Win_Lose, na.rm = TRUE),
                 num_of_locations_mat = uniqueN(BR_FIELD_NAME),
                 check_yield_mat = mean(YIELD_H, na.rm = TRUE)), by = .(Prod_RM_Group)]
  
  .df.mat <- unique(.df.yld[, .(Prod_RM_Group, yld_adv_mat, win_rate_mat, data_points_mat, comparisons_won_mat, num_of_locations_mat, check_yield_mat)])
  .df.mat <- rbindlist(list(.df.mat, .df.total), fill = TRUE)
  .df.mat[, `:=`(yld_adv_mat = round(yld_adv_mat, 1), 
                 win_rate_mat = round(win_rate_mat, 1), 
                 check_yield_mat = round(check_yield_mat, 1))]
  .df.mat <- .df.mat[num_of_locations_mat >= 5, comp_grp_mat := cut(num_of_locations_mat, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5))]
  
  if (age) {
    .df.yld[, `:=`(yld_adv_age = mean(Yield_Diff, na.rm = TRUE), 
                   win_rate_age = sum(Win_Lose, na.rm = TRUE)/.N*100,
                   data_points_age = .N,
                   comparisons_won_age = sum(Win_Lose, na.rm = TRUE),
                   num_of_locations_age = uniqueN(BR_FIELD_NAME),
                   check_yield_age = mean(YIELD_H, na.rm = TRUE)), by = .(PROJECTED_AGE)]
    
    .df.age <- .df.yld[PROJECTED_AGE %in% c(0,1,2,3,4,5)]
    .df.age <- unique(.df.age[, .(PROJECTED_AGE, yld_adv_age, win_rate_age, data_points_age, comparisons_won_age, num_of_locations_age, check_yield_age)])
    .df.age[, `:=`(yld_adv_age = round(yld_adv_age, 1), 
                   win_rate_age = round(win_rate_age, 1), 
                   check_yield_age = round(check_yield_age, 1))]
    .df.age <- .df.age[num_of_locations_age >= 5, comp_grp := cut(num_of_locations_age, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5))]
    
    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }
  return(list("region" = .df.sls, "RM" = .df.mat))
}

# Example usage
summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = TRUE)
summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist.previous)
