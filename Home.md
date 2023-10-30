if (params$country == "can") {

    dfS.gad8 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'RR2X' & CM_Trait_C == "ENLIST E3"]

    df.gad8.rm <- calculate_measures(dfS.gad8, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

    df.gad8.all <- calculate_measures(dfS.gad8, by_cols = 'Product_Stage_H')
    df.gad8.all$Prod_RM_Group <- 'Overall'

    df.gad8 <- rbind(df.gad8.rm, df.gad8.all)

    df.gadtab8 <- calculate_measures(dfS.gad8, by_cols = 'Prod_RM_Group')

}
