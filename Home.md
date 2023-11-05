library(data.table)

# Convert df2 to data.table
setDT(df2)

# df21 equivalent in data.table
df21 <- unique(df2[, .(Prod_RM_Group, Product_Stage_H, Product_H)])
df21 <- df21[, .(Product_H_combined = paste(Product_H, collapse = "\n")), by = .(Prod_RM_Group, Product_Stage_H)]

# df22 equivalent in data.table
df22 <- unique(df2[, .(Prod_RM_Group, Product_Stage_H, Product_C)])
df22 <- df22[, .(Product_C_combined = paste(Product_C, collapse = "\n")), by = .(Prod_RM_Group, Product_Stage_H)]

# df23 equivalent in data.table (merge)
df23 <- merge(df21, df22, by = c("Prod_RM_Group", "Product_Stage_H"))

# df24 equivalent in data.table
df24 <- df23[order(Prod_RM_Group, Product_Stage_H)]
setnames(df24, c("Prod_RM_Group", "Product_Stage_H", "Product_H_combined", "Product_C_combined"), c("Product RM Group", "Product Type", "Head", "Comparison"))

# Assuming generate_table_repeat_header() can take a data.table as input
generate_table_repeat_header(df24)

# Combine product column function equivalent in data.table
combine_product_column_dt <- function(data, column_name) {
  data <- unique(data[, .(Prod_RM_Group, Product_Stage_H, get(column_name))])
  data[, .(new_column = paste(get(column_name), collapse = "\n")), by = .(Prod_RM_Group, Product_Stage_H)]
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
