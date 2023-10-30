dfS.gad6 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'RR2X' & CM_Trait_C == "RR2X"]

df.gad6.rm <- dfS.gad6[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad6.all <- dfS.gad6[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad6.all$Prod_RM_Group <- 'Overall'

df.gad6 <- rbind(df.gad6.rm, df.gad6.all)

df.gadtab6 <- dfS.gad6[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']

# For gad7
dfS.gad7 <- dfS.can[Brand_Abbrev_C == 'SYN' & CM_Trait_H == 'RR2X' & CM_Trait_C == "RR2X"]
df.gad7.rm <- calculate_measures(dfS.gad7, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad7.all <- calculate_measures(dfS.gad7, by_cols = 'Product_Stage_H')
df.gad7.all$Prod_RM_Group <- 'Overall'
df.gad7 <- rbind(df.gad7.rm, df.gad7.all)
df.gadtab7 <- calculate_measures(dfS.gad7, by_cols = 'Prod_RM_Group')
