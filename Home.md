library(data.table)

# Convert df2 and df3 to data.table
setDT(df2)
setDT(df3)

# Function to combine product columns
combine_product_column_dt <- function(data, column_name) {
  data[, .(new_column = paste(unique(get(column_name)), collapse = "\n")),
       by = .(Prod_RM_Group, Product_Stage_H)]
}

# Applying the function for Product_H and Product_C
df31 <- combine_product_column_dt(df3, "Product_H")
setnames(df31, "new_column", "Product_H_combined")

df32 <- combine_product_column_dt(df3, "Product_C")
setnames(df32, "new_column", "Product_C_combined")

# Merging the data.tables
df33 <- merge(df31, df32, by = c("Prod_RM_Group", "Product_Stage_H"))

# Ordering the data.table
df34 <- df33[order(Prod_RM_Group, Product_Stage_H)]
setnames(df34, c("Prod_RM_Group", "Product_Stage_H", "Product_H_combined", "Product_C_combined"), c("Product RM Group", "Product Type", "Head", "Comparison"))

# Assuming generate_table_repeat_header() can take a data.table as input
generate_table_repeat_header(df34)
