dfS.gad2 <- get_country_data(params$country, CM_Trait_Matched_Flag == T)
df.gad2.rm <- calculate_measures(dfS.gad2, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad2.all <- calculate_measures(dfS.gad2, by_cols = 'Product_Stage_H')
df.gad2.all$Prod_RM_Group <- 'Overall'
df.gadtab1 <- calculate_measures(dfS.gad2, by_cols = 'Prod_RM_Group')
df.gad2 <- rbind(df.gad2.rm, df.gad2.all)

# For gad3
dfS.gad3 <- get_country_data(params$country, CM_Trait_H == 'XF')
df.gad3.rm <- calculate_measures(dfS.gad3, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad3.all <- calculate_measures(dfS.gad3, by_cols = 'Product_Stage_H')
df.gad3.all$Prod_RM_Group <- 'Overall'
df.gadtab3 <- calculate_measures(dfS.gad3, by_cols = 'Prod_RM_Group')
df.gad3 <- rbind(df.gad3.rm, df.gad3.all)