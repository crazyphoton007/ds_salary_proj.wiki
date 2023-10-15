# Subset the DataFrame
df2 <- df[df$Trait_Package == "Above&Below", ]

# Factorize Prod_RM_Group
df2$Prod_RM_Group <- factor(df2$Prod_RM_Group, ordered = TRUE, levels = c("70", "75", "80", "85", "90", "95", "100", "105", "110", "115", "120"))

# Sort df2 by Prod_RM_Group
df2 <- df2[order(df2$Prod_RM_Group), ]

# Calculate adv, num_locations, unique_comparisons, and ind_comparisons by Prod_RM_Group and Product_Stage_H
df2p <- df2[, c('adv', 'num_locations', 'unique_comparisons', 'ind_comparisons') := 
              list(mean(Yield_Diff, na.rm = TRUE),
                   length(unique(FIELD_NAME)),
                   length(unique(paste(Product_H, Product_C))),
                   length(Yield_Diff)),
            by = c('Prod_RM_Group', 'Product_Stage_H')]

# Create unique df2p
df2p <- unique(df2p[, list(Prod_RM_Group, Product_Stage_H, adv, num_locations, unique_comparisons, ind_comparisons)])

# Calculate adv, num_locations, unique_comparisons, and ind_comparisons by Prod_RM_Group
df2t <- df2[, c('adv', 'num_locations', 'unique_comparisons', 'ind_comparisons') := 
              list(mean(Yield_Diff, na.rm = TRUE),
                   length(unique(FIELD_NAME)),
                   length(unique(paste(Product_H, Product_C))),
                   length(Yield_Diff)),
            by = c('Prod_RM_Group')]

# Create unique df2t
df2t <- unique(df2t[, list(Prod_RM_Group, adv, num_locations, unique_comparisons, ind_comparisons)])
