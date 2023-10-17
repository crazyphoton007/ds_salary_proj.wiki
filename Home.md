library(data.table)

# Define the summarizing function
summarize_data <- function(data, by_group) {
  data[, .(adv = mean(Yield_Diff, na.rm = TRUE),
           num_locations = length(unique(get("FIELD_NAME"))),
           unique_comparisons = length(unique(paste(get("Product_H"), get("Product_C")))),
           ind_comparisons = length(get("Yield_Diff"))),
       by = by_group]
}

# Apply the function to the different data.tables and by groups
df2p <- summarize_data(df2, c("Prod_RM_Group", "Product_Stage_H"))
df2t <- summarize_data(df2, "Prod_RM_Group")

df3p <- summarize_data(df3, c("Prod_RM_Group", "Product_Stage_H"))
df3t <- summarize_data(df3, "Prod_RM_Group")

