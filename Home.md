calculate_stats <- function(df, group_cols) {
  # Convert group_cols to a list if it's not already
  if (!is.list(group_cols)) {
    group_cols <- list(group_cols)
  }
  
  # Wrap each item of group_cols in as.name to ensure they're interpreted as column names
  group_cols <- lapply(group_cols, as.name)
  
  df[, .(adv = mean(Yield_Diff, na.rm = TRUE),
         num_locations = length(unique(FIELD_NAME)),
         unique_comparisons = length(unique(paste(Product_H, Product_C))),
         ind_comparisons = length(Yield_Diff)),
      by = group_cols]
}

group_cols1 <- c("Prod_RM_Group", "Product_Stage_H")
group_cols2 <- "Prod_RM_Group"

df2p <- calculate_stats(df2, group_cols1)
df3p <- calculate_stats(df3, group_cols1)
df3t <- calculate_stats(df3, group_cols2)
