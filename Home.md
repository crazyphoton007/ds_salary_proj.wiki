# Assuming df_common_checks_rm70_85_table is your data frame

# Combine rows with the same MARKET value
combined_df <- aggregate(. ~ MARKET, data = df_common_checks_rm70_85_table, FUN = function(x) unique(x))

# Sort BASE_PEDIGREE_REBUILD_C in alphabetical order
combined_df <- combined_df[order(combined_df$MARKET, combined_df$BASE_PEDIGREE_REBUILD_C),]

# Check if the table is empty
if (nrow(combined_df) == 0) {
  print(paste("No product information of common checks available for", paste(c("RM070", "RM075", "RM080", "RM085"), collapse = ", ")))
} else {
  # Your kable and styling code here
}
