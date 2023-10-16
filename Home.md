# Subset for specific Trait_Package
df3 <- subset(df, Trait_Package == "Above")

# Order the levels for Prod_RM_Group
df3[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = c("70", "75", "80", "85", "90", "95", "100", "105", "110", "115", "120"))]

# Sort by Prod_RM_Group
df3 <- df3[order(Prod_RM_Group)]

# Aggregate calculations for df3p
df3p <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
            by = .(Prod_RM_Group, Product_Stage_H)]
df3p <- unique(df3p)

# Aggregate calculations for df3t
df3t <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
            by = Prod_RM_Group]
df3t <- unique(df3t)
