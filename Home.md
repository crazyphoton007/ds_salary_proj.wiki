calculate_stats <- function(df, group_cols) {
  group_list <- as.list(group_cols)
  df[, .(adv = mean(Yield_Diff, na.rm = TRUE),
         num_locations = length(unique(FIELD_NAME)),
         unique_comparisons = length(unique(paste(Product_H, Product_C))),
         ind_comparisons = length(Yield_Diff)),
      by = group_list]
}
