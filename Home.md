generate_summary_tables <- function(.df, age = FALSE) {
  setDT(.df) # Convert to data.table
  .df[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
  .df.yld <- .df[Yld_Diff_Less15_flag == TRUE]
  .df.total <- list("Total", mean(.df.yld$Yield_Diff, na.rm = TRUE),
                    (sum(.df.yld$Win_Lose, na.rm = TRUE) / .N * 100),
                    .N, sum(.df.yld$Win_Lose, na.rm = TRUE),
                    uniqueN(.df.yld$BR_FIELD_NAME),
                    mean(.df.yld$YIELD_H, na.rm = TRUE))
  
  .df.yld[, c('yld_adv_sls', 'win_rate_sls', 'data_points', 'comparisons_won', 'num_of_locations', 'check_yield') := 
            list(mean(Yield_Diff, na.rm = TRUE), 
                 sum(Win_Lose, na.rm = TRUE) / .N * 100,
                 .N, sum(Win_Lose, na.rm = TRUE), uniqueN(BR_FIELD_NAME), mean(YIELD_H, na.rm = TRUE)),
          by = 'REGION_NAME']
  
  .df.sls <- unique(.df.yld[, list(REGION_NAME, yld_adv_sls, win_rate_sls, data_points, comparisons_won, num_of_locations, check_yield)])
  .df.sls <- rbindlist(list(.df.sls, .df.total))
  .df.sls[, `:=` (yld_adv_sls = round(yld_adv_sls, 1),
                  win_rate_sls = round(win_rate_sls, 1),
                  check_yield = round(check_yield, 1))]
  
  .df.sls <- .df.sls[num_of_locations >= 5]
  .df.sls[, comp_grp := fifelse(num_of_locations >= 5 & num_of_locations < 11, 1,
                                fifelse(num_of_locations >= 11 & num_of_locations < 26, 2,
                                        fifelse(num_of_locations >= 26 & num_of_locations < 51, 3,
                                                fifelse(num_of_locations >= 51 & num_of_locations < 100, 4, 5))))]

  .df.yld[, c('yld_adv_mat', 'win_rate_mat', 'data_points_mat', 'comparisons_won_mat', 'num_of_locations_mat', 'check_yield_mat') := 
            list(mean(Yield_Diff, na.rm = TRUE), 
                 sum(Win_Lose, na.rm = TRUE) / .N * 100,
                 .N, sum(Win_Lose, na.rm = TRUE), uniqueN(BR_FIELD_NAME), mean(YIELD_H, na.rm = TRUE)),
          by = 'Prod_RM_Group']
  
  .df.mat <- unique(.df.yld[, list(Prod_RM_Group, yld_adv_mat, win_rate_mat, data_points_mat, comparisons_won_mat, num_of_locations_mat, check_yield_mat)])
  .df.mat <- rbindlist(list(.df.mat, .df.total))
  .df.mat[, `:=` (yld_adv_mat = round(yld_adv_mat, 1),
                  win_rate_mat = round(win_rate_mat, 1),
                  check_yield_mat = round(check_yield_mat, 1))]
  
  .df.mat <- .df.mat[num_of_locations_mat >= 5]
  .df.mat[, comp_grp_mat := fifelse(num_of_locations_mat >= 5 & num_of_locations_mat < 11, 1,
                                    fifelse(num_of_locations_mat >= 11 & num_of_locations_mat < 26, 2,
                                            fifelse(num_of_locations_mat >= 26 & num_of_locations_mat < 51, 3,
                                                    fifelse(num_of_locations_mat >= 51 & num_of_locations_mat < 100, 4, 5))))]

  if (age) {
    .df.yld[, c('yld_adv_age', 'win_rate_age', 'data_points_age', 'comparisons_won_age', 'num_of_locations_age', 'check_yield_age') := 
              list(mean(Yield_Diff, na.rm = TRUE), 
                   sum(Win_Lose, na.rm = TRUE) / .N * 100,
                   .N, sum(Win_Lose, na.rm = TRUE), uniqueN(BR_FIELD_NAME), mean(YIELD_H, na.rm = TRUE)),
            by = 'PROJECTED_AGE']
    
    .df.age <- .df.yld[PROJECTED_AGE %in% 0:5]
    .df.age <- unique(.df.age[, list(PROJECTED_AGE, yld_adv_age, win_rate_age, data_points_age, comparisons_won_age, num_of_locations_age, check_yield_age)])
    .df.age[, `:=` (yld_adv_age = round(yld_adv_age, 1),
                    win_rate_age = round(win_rate_age, 1),
                    check_yield_age = round(check_yield_age, 1))]
    
    .df.age <- .df.age[num_of_locations_age >= 5]
    .df.age[, comp_grp := fifelse(num_of_locations_age >= 5 & num_of_locations_age < 11, 1,
                                  fifelse(num_of_locations_age >= 11 & num_of_locations_age < 26, 2,
                                          fifelse(num_of_locations_age >= 26 & num_of_locations_age < 51, 3,
                                                  fifelse(num_of_locations_age >= 51 & num_of_locations_age < 100, 4, 5))))]

    # Convert relevant variables to factors
    .df.sls$REGION_NAME <- as.factor(.df.sls$REGION_NAME)
    .df.sls$comp_grp <- as.factor(.df.sls$comp_grp)

    .df.mat$Prod_RM_Group <- as.factor(.df.mat$Prod_RM_Group)
    .df.mat$comp_grp_mat <- as.factor(.df.mat$comp_grp_mat)
    
    .df.age$PROJECTED_AGE <- as.factor(.df.age$PROJECTED_AGE)
    .df.age$comp_grp <- as.factor(.df.age$comp_grp)

    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }

  # Convert relevant variables to factors
  .df.sls$REGION_NAME <- as.factor(.df.sls$REGION_NAME)
  .df.sls$comp_grp <- as.factor(.df.sls$comp_grp)

  .df.mat$Prod_RM_Group <- as.factor(.df.mat$Prod_RM_Group)
  .df.mat$comp_grp_mat <- as.factor(.df.mat$comp_grp_mat)

  return(list("region" = .df.sls, "RM" = .df.mat))
}
