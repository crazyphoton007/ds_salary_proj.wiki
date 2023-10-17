calculate_stats <- function(df, group_cols) {
  if (is.character(group_cols)) {
    by_expr = substitute(group_cols)
  } else {
    by_expr = as.list(substitute(group_cols)[[2]])
  }
  
  df[, .(adv = mean(Yield_Diff, na.rm = TRUE),
         num_locations = length(unique(FIELD_NAME)),
         unique_comparisons = length(unique(paste(Product_H, Product_C))),
         ind_comparisons = length(Yield_Diff)),
      by = by_expr]
}