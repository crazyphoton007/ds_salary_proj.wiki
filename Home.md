generate_summary_tables <- function(.df, age = FALSE) {
  require(data.table) # Make sure the library is loaded
  setDT(.df) # Convert to data.table
  .df[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
  .df.yld <- .df[Yld_Diff_Less15_flag == TRUE]
  .df.total <- list("Total", mean(.df.yld$Yield_Diff, na.rm = TRUE),
                    (sum(.df.yld$Win_Lose, na.rm = TRUE) / .N * 100),
                    .N, sum(.df.yld$Win_Lose, na.rm = TRUE),
                    uniqueN(.df.yld$BR_FIELD_NAME),
                    mean(.df.yld$YIELD_H, na.rm = TRUE))
  
  # Summary for sales regions
  .df.yld[, `:=` (yld_adv_sls = round(mean(Yield_Diff, na.rm = TRUE), 1),
                  win_rate_sls = round(sum(Win_Lose, na.rm = TRUE) / .N * 100, 1),
                  data_points = .N,
                  comparisons_won = sum(Win_Lose, na.rm = TRUE),
                  num_of_locations = uniqueN(BR_FIELD_NAME),
                  check_yield = round(mean(YIELD_H, na.rm = TRUE), 1)), 
          by = 'REGION_NAME']
  
  .df.sls <- .df.yld[, .(REGION_NAME, yld_adv_sls, win_rate_sls, data_points, comparisons_won, num_of_locations, check_yield)]
  .df.sls <- unique(.df.sls)
  .df.sls <- rbindlist(list(.df.sls, .df.total))
  .df.sls <- .df.sls[num_of_locations >= 5]
  .df.sls[, comp_grp := as.factor(ifelse(num_of_locations >= 5 & num_of_locations < 11, 1,
                                  ifelse(num_of_locations >= 11 & num_of_locations < 26, 2,
                                  ifelse(num_of_locations >= 26 & num_of_locations < 51, 3,
                                  ifelse(num_of_locations >= 51 & num_of_locations < 100, 4, 5)))))]

  # Summary for material groups
  .df.yld[, `:=` (yld_adv_mat = round(mean(Yield_Diff, na.rm = TRUE), 1),
                  win_rate_mat = round(sum(Win_Lose, na.rm = TRUE) / .N * 100, 1),
                  data_points_mat = .N,
                  comparisons_won_mat = sum(Win_Lose, na.rm = TRUE),
                  num_of_locations_mat = uniqueN(BR_FIELD_NAME),
                  check_yield_mat = round(mean(YIELD_H, na.rm = TRUE), 1)),
          by = 'Prod_RM_Group']
  
  .df.mat <- .df.yld[, .(Prod_RM_Group, yld_adv_mat, win_rate_mat, data_points_mat, comparisons_won_mat, num_of_locations_mat, check_yield_mat)]
  .df.mat <- unique(.df.mat)
  .df.mat <- rbindlist(list(.df.mat, .df.total))
  .df.mat <- .df.mat[num_of_locations_mat >= 5]
  .df.mat[, comp_grp_mat := as.factor(ifelse(num_of_locations_mat >= 5 & num_of_locations_mat < 11, 1,
                                       ifelse(num_of_locations_mat >= 11 & num_of_locations_mat < 26, 2,
                                       ifelse(num_of_locations_mat >= 26 & num_of_locations_mat < 51, 3,
                                       ifelse(num_of_locations_mat >= 51 & num_of_locations_mat < 100, 4, 5)))))]

  if (age) {
    # Summary for age groups
    .df.yld[, `:=` (yld_adv_age = round(mean(Yield_Diff, na.rm = TRUE), 1),
                    win_rate_age = round(sum(Win_Lose, na.rm = TRUE) / .N * 100, 1),
                    data_points_age = .N,
                    comparisons_won_age = sum(Win_Lose, na.rm = TRUE),
                    num_of_locations_age = uniqueN(BR_FIELD_NAME),
                    check_yield_age = round(mean(YIELD_H, na.rm = TRUE), 1)),
            by = 'PROJECTED_AGE']
    
    .df.age <- .df.yld[PROJECTED_AGE %in% 0:5]
    .df.age <- unique(.df.age)
    .df.age <- .df.age[num_of_locations_age >= 5]
    .df.age[, comp_grp := as.factor(ifelse(num_of_locations_age >= 5 & num_of_locations_age < 11, 1,
                                      ifelse(num_of_locations_age >= 11 & num_of_locations_age < 26, 2,
                                      ifelse(num_of_locations_age >= 26 & num_of_locations_age < 51, 3,
                                      ifelse(num_of_locations_age >= 51 & num_of_locations_age < 100, 4, 5)))))]

    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }

  return(list("region" = .df.sls, "RM" = .df.mat))
}
