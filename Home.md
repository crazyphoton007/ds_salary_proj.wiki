df2p <- df2[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
            by = .(Prod_RM_Group, Product_Stage_H)]

df3p <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
            by = .(Prod_RM_Group, Product_Stage_H)]


df3t <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
            by = Prod_RM_Group]


