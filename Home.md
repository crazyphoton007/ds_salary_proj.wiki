library(data.table)

# Helper function to calculate common summaries
calculate_summary <- function(.df, by, additional_cols = NULL) {
  sel_cols <- c(by, c('yld_adv_sls','win_rate_sls','data_points','num_of_locations','check_yield', additional_cols))
  
  # Filter and select relevant columns
  .df <- .df[!is.na(.df[[by]]), ..sel_cols, with=FALSE]
  
  # Convert specific column to factor
  .df[[by]] <- as.factor(.df[[by]])
  
  # Compute comp_grp and filter rows
  .df[num_of_locations > 10, comp_grp := cut(num_of_locations, breaks=c(11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4))]
  
  return(.df)
}

generate_summary_tables <- function(.df, by) {
  .df[, c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)*100/.N,
              .N, sum(Win_Lose), uniqueN(BR_FIELD_NAME), mean(YIELD_H, na.rm=TRUE)),
         by = by]
  return(calculate_summary(.df, by, "comparisons_won"))
}

generate_summary_tables_moisture <- function(.df, by) {
  .df[, c('yld_adv_sls','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)*100/.N,
              .N, mean(MST_Diff, na.rm = TRUE), uniqueN(BR_FIELD_NAME), mean(YIELD_H, na.rm=TRUE)),
         by = by]
  return(calculate_summary(.df, by, "moisture_adv_sls"))
}

generate_year_summary_tables <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[, c('yld_delta','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)*100/.N,
              .N, sum(Win_Lose), uniqueN(BR_FIELD_NAME), mean(YIELD_H, na.rm=TRUE)),
         by = c('Prod_RM_Group','PROJECTED_AGE_H')]
  return(calculate_summary(dataframe_yr01, c('Prod_RM_Group', 'PROJECTED_AGE_H'), "comparisons_won"))
}

generate_year_summary_tables_moisture <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[, c('yld_delta','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)*100/.N,
              .N, mean(MST_Diff, na.rm = TRUE), uniqueN(BR_FIELD_NAME), mean(YIELD_H, na.rm=TRUE)),
         by = c('Prod_RM_Group','PROJECTED_AGE_H')]
  return(calculate_summary(dataframe_yr01, c('Prod_RM_Group', 'PROJECTED_AGE_H'), "moisture_adv_sls"))
}
