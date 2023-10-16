df2 <- subset(df, Trait_Package == "Above&Below")

df2[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = c("70", "75", "80", "85", "90", "95", "100", "105", "110", "115", "120"))]
df2 <- df2[order(df2$Prod_RM_Group),]

df2p <- df2[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
            by = .(Prod_RM_Group, Product_Stage_H)]
df2p <- unique(df2p[, .(Prod_RM_Group, Product_Stage_H, adv, num_locations, unique_comparisons, ind_comparisons)])

df2t <- df2[, .(adv = mean(Yield_Diff, na.rm = TRUE),
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = length(Yield_Diff)),
            by = .(Prod_RM_Group)]
df2t <- unique(df2t[, .(Prod_RM_Group, adv, num_locations, unique_comparisons, ind_comparisons)])
