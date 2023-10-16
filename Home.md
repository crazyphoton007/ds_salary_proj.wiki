# Filtering dataset based on Trait_Package
df3 <- subset(df, Trait_Package == "Above")

# Ordering Prod_RM_Group as factor and sorting df3 by it
df3[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, 
                              levels = c("70", "75", "80", "85", "90", "95", "100", 
                                         "105", "110", "115", "120"))]
df3 <- df3[order(Prod_RM_Group)]

# Summarizing data by 'Prod_RM_Group' and 'Product_Stage_H'
df3p <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE), 
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = .N), 
            by = .(Prod_RM_Group, Product_Stage_H)]
df3p <- unique(df3p)

# Summarizing data by 'Prod_RM_Group'
df3t <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE), 
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = .N), 
            by = Prod_RM_Group]
df3t <- unique(df3t)
