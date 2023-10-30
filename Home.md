# For gad4
dfS.gad4 <- get_country_data(params$country, BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3")

df.gad4.rm <- calculate_measures(dfS.gad4, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad4.all <- calculate_measures(dfS.gad4, by_cols = 'Product_Stage_H')
df.gad4.all$Prod_RM_Group <- 'Overall'
df.gad4 <- rbind(df.gad4.rm, df.gad4.all)
df.gadtab4 <- calculate_measures(dfS.gad4, by_cols = 'Prod_RM_Group')

# For gad5
dfS.gad5 <- if (params$country == "usa") {
    dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]
} else {
    dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "RR2X"]
}

df.gad5.rm <- calculate_measures(dfS.gad5, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad5.all <- calculate_measures(dfS.gad5, by_cols = 'Product_Stage_H')
df.gad5.all$Prod_RM_Group <- 'Overall'
df.gad5 <- rbind(df.gad5.rm, df.gad5.all)
df.gadtab5 <- calculate_measures(dfS.gad5, by_cols = 'Prod_RM_Group')

# For gad7
dfS.gad7 <- dfS.can[Brand_Abbrev_C == 'SYN' & CM_Trait_H == 'RR2X' & CM_Trait_C == "RR2X"]
df.gad7.rm <- calculate_measures(dfS.gad7, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad7.all <- calculate_measures(dfS.gad7, by_cols = 'Product_Stage_H')
df.gad7.all$Prod_RM_Group <- 'Overall'
df.gad7 <- rbind(df.gad7.rm, df.gad7.all)
df.gadtab7 <- calculate_measures(dfS.gad7, by_cols = 'Prod_RM_Group')
