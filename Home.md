calculate_stats <- function(df, ...) {
  df[, .(adv = mean(Yield_Diff, na.rm = TRUE),
         num_locations = length(unique(FIELD_NAME)),
         unique_comparisons = length(unique(paste(Product_H, Product_C))),
         ind_comparisons = length(Yield_Diff)),
      by = ..group_cols]
}

group_cols1 <- list(Prod_RM_Group, Product_Stage_H)
group_cols2 <- list(Prod_RM_Group)

df2p <- calculate_stats(df2, group_cols = group_cols1)
df3p <- calculate_stats(df3, group_cols = group_cols1)
df3t <- calculate_stats(df3, group_cols = group_cols2)
