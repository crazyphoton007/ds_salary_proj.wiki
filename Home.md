df3 <- subset(df, Trait_Package == "Above")

df3[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, 
                              levels = c("70", "75", "80", "85", "90", "95", "100", 
                                         "105", "110", "115", "120"))]
df3 <- df3[order(Prod_RM_Group)]

## Summarizing data by 'Prod_RM_Group' and 'Product_Stage_H'
df3p <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE), 
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = .N), 
            by = .(Prod_RM_Group, Product_Stage_H)]
df3p <- unique(df3p)

## Summarizing data by 'Prod_RM_Group'
df3t <- df3[, .(adv = mean(Yield_Diff, na.rm = TRUE), 
                num_locations = length(unique(FIELD_NAME)),
                unique_comparisons = length(unique(paste(Product_H, Product_C))),
                ind_comparisons = .N), 
            by = Prod_RM_Group]

df3t <- unique(df3t)



df3 <- subset(df,(df$Trait_Package == "Above") )
df3[, Prod_RM_Group:= factor(Prod_RM_Group, ordered = T, levels = c("70", "75", "80", "85", "90","95", "100", "105", "110", "115", "120"))]
df3<- df3[order(df3$Prod_RM_Group),]
df3p<- df3[, c('adv','num_locations','unique_comparisons','ind_comparisons') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              length(unique(FIELD_NAME)),length(unique(paste(Product_H,Product_C))),
              length(Yield_Diff)),
       by = c('Prod_RM_Group','Product_Stage_H')]
df3p <- unique(df3p[, list(Prod_RM_Group, Product_Stage_H, adv,num_locations,unique_comparisons,ind_comparisons)])
# df3p <- filter(df3p, (num_locations <=20 |  (num_locations > 20 & ind_comparisons >10)) )
 
df3t <- df3[, c('adv','num_locations','unique_comparisons','ind_comparisons') :=
         list(mean(Yield_Diff, na.rm = TRUE),
              length(unique(FIELD_NAME)),length(unique(paste(Product_H,Product_C))),
              length(Yield_Diff)),
       by = c('Prod_RM_Group')]
df3t <- unique(df3t[, list(Prod_RM_Group,adv,num_locations,unique_comparisons,ind_comparisons)])













