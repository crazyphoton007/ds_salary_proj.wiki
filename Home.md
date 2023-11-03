# Subset for Trait_Package == "Above&Below"
df2 <- df[Trait_Package == "Above&Below"]
df2[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = as.character(70:120))]
setorder(df2, Prod_RM_Group)

df2p <- summarize_data(df2, c("Prod_RM_Group", "Product_Stage_H"))
df2p <- unique(df2p[, .(Prod_RM_Group, Product_Stage_H, adv, num_locations, unique_comparisons, ind_comparisons)])

df2t <- summarize_data(df2, "Prod_RM_Group")
df2t <- unique(df2t[, .(Prod_RM_Group, adv, num_locations, unique_comparisons, ind_comparisons)])

# Plotting and table generation for df2
# ... (Your plotting and table generation code here)

# Subset for Trait_Package == "Above"
df3 <- df[Trait_Package == "Above"]
df3[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = as.character(70:120))]
setorder(df3, Prod_RM_Group)

df3p <- summarize_data(df3, c("Prod_RM_Group", "Product_Stage_H"))
df3p <- unique(df3p[, .(Prod_RM_Group, Product_Stage_H, adv, num_locations, unique_comparisons, ind_comparisons)])

df3t <- summarize_data(df3, "Prod_RM_Group")
df3t <- unique(df3t[, .(Prod_RM_Group, adv, num_locations, unique_comparisons, ind_comparisons)])

# Plotting and table generation for df3
# ... (Your plotting and table generation code here)

# Products in Above&Below Ground
df2 <- df[Trait_Package == "Above&Below"]
df2[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = as.character(70:120))]
setorder(df2, Prod_RM_Group)

# Combination of products
df21 <- df2[, .(Product_H_combined = paste(Product_H, collapse = "\n")), by = .(Prod_RM_Group, Product_Stage_H)]
df22 <- df2[, .(Product_C_combined = paste(Product_C, collapse = "\n")), by = .(Prod_RM_Group, Product_Stage_H)]
df23 <- merge(df21, df22, by = c("Prod_RM_Group", "Product_Stage_H"))
setorder(df23, Prod_RM_Group, Product_Stage_H)

setnames(df23, c("Prod_RM_Group", "Product_Stage_H", "Product_H_combined", "Product_C_combined"), 
         c("Product RM Group", "Product Type", "Head", "Comparison"))

# Table generation for df23
# ... (Your table generation code here)

# Products in Above Ground Graphs
combine_product_column <- function(data, column_name) {
  data[, .(new_column = paste(get(column_name), collapse = "\n")), by = .(Prod_RM_Group, Product_Stage_H)]
}

df31 <- combine_product_column(df3, "Product_H")
setnames(df31, "new_column", "Product_H_combined")

df32 <- combine_product_column(df3, "Product_C")
setnames(df32, "new_column", "Product_C_combined")

df33 <- merge(df31, df32, by = c("Prod_RM_Group", "Product_Stage_H"))
setorder(df33, Prod_RM_Group, Product_Stage_H)

setnames(df33, c("Prod_RM_Group", "Product_Stage_H", "Product_H_combined", "Product_C_combined"), 
         c("Product RM Group", "Product Type", "Head", "Comparison"))

# Table generation for df33
# ... (Your table generation code here)
