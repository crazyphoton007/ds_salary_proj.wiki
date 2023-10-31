compute_summary_stats <- function(data, group_by_field) {
  data[, .(yld_adv = mean(Yield_Diff, na.rm = TRUE),
           win_rate = sum(Win_Lose) / length(Win_Lose) * 100,
           data_points = length(Yield_Diff),
           comparisons_won = sum(Win_Lose),
           num_of_locations = length(unique(BR_FIELD_NAME)),
           check_yield = mean(YIELD_H)),
       by = group_by_field]
}

generate_summary_tables <- function(.df, age = FALSE) {
  .df$Prod_RM_Group <- gsub("'","", .df$Prod_RM_Group)
  .df.yld <- data.table(.df %>% filter(Yld_Diff_Less15_flag == TRUE))
  .df.total <- list("Total", mean(.df.yld$Yield_Diff),
                    (sum(.df.yld$Win_Lose) / length(.df.yld$Win_Lose) * 100),
                    length(.df.yld$Yield_Diff), sum(.df.yld$Win_Lose),
                    length(unique(.df.yld$BR_FIELD_NAME)),
                    mean(.df.yld$YIELD_H))
  
  # Compute summary stats for different groups
  .df.yld.sls <- compute_summary_stats(.df.yld, "REGION_NAME")
  .df.yld.mat <- compute_summary_stats(.df.yld, "Prod_RM_Group")
  .df.yld.age <- if (age) compute_summary_stats(.df.yld, "PROJECTED_AGE") else NULL

  # Function to process the computed summary stats
  process_summary_stats <- function(df, total, suffix = "") {
    df <- unique(df)
    df <- rbind(df, total)
    cols_to_round <- c(paste0("yld_adv", suffix), paste0("win_rate", suffix), paste0("check_yield", suffix))
    df[, (cols_to_round) := lapply(.SD, round, 1), .SDcols = cols_to_round]
    df <- df[get(paste0("num_of_locations", suffix)) >= 5]
    df <- df %>% mutate(!!paste0("comp_grp", suffix) := cut(get(paste0("num_of_locations", suffix)),
                                                           breaks = c(5, 11, 26, 51, 100, 999999999),
                                                           include.lowest = TRUE,
                                                           labels = c(1, 2, 3, 4, 5)))
    df
  }

  # Process the summary stats
  .df.sls <- process_summary_stats(.df.yld.sls, .df.total, "_sls")
  .df.mat <- process_summary_stats(.df.yld.mat, .df.total, "_mat")
  
  # If age flag is set, process age stats
  if (age && !is.null(.df.yld.age)) {
    .df.age <- process_summary_stats(.df.yld.age, .df.total, "_age")
    .df.age <- .df.age[PROJECTED_AGE %in% c(0, 1, 2, 3, 4, 5)]
    return(list("region" = .df.sls, "RM" = .df.mat, "age" = .df.age))
  }
  
  return(list("region" = .df.sls, "RM" = .df.mat))
}

# Use the function to generate summary tables
summary_tables_asgrow_pioneer_rrxtendFlex_enlist <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist, age = TRUE)

summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous <- generate_summary_tables(dfS.asgrow.pioneer.rrxtendFlex.enlist.previous)
