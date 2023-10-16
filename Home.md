# Subset the DataFrame
df3 <- df[df$Trait_Package == "Above", ]

# Reorder Prod_RM_Group
df3$Prod_RM_Group <- factor(df3$Prod_RM_Group, ordered = TRUE, levels = c("70", "75", "80", "85", "90", "95", "100", "105", "110", "115", "120"))

# Calculate df3p
df3p <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
           by = .(Prod_RM_Group, Product_Stage_H)]

# Calculate df3t
df3t <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
           by = .(Prod_RM_Group)]

# Remove duplicates from df3p and df3t
df3p <- unique(df3p)
df3t <- unique(df3t)
