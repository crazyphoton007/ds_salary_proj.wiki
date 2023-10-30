if (params$country == "usa") {
    dfS.gad4 <- dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
} else if (params$country == "can") {
    dfS.gad4 <- dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
} else {
    stop("Invalid country specified.")
}



df.gad4.rm <- dfS.gad4[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad4.all <- dfS.gad4[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad4.all$Prod_RM_Group <- 'Overall'

df.gad4 <- rbind(df.gad4.rm, df.gad4.all)

df.gadtab4 <- dfS.gad4[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']

```{r}

dfS.gad5 <- if (params$country == "usa") {
    dfS.usa[BRAND_C == 'PIONEER' & CM_Trait_C == 'ENLIST E3' & BRAND_H == 'MSTECH' & CM_Trait_C == "ENLIST E3"]
} else {
    dfS.can[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "RR2X"]
}


df.gad5.rm <- dfS.gad5[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]
  

df.gad5.all <- dfS.gad5[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad5.all$Prod_RM_Group <- 'Overall'
  
df.gad5 <- rbind(df.gad5.rm, df.gad5.all)
  
df.gadtab5 <- dfS.gad5[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']

```

dfS.gad7 <- dfS.can[Brand_Abbrev_C == 'SYN' & CM_Trait_H == 'RR2X' & CM_Trait_C == "RR2X"]
 
df.gad7.rm <- dfS.gad7[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad7.all <- dfS.gad7[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad7.all$Prod_RM_Group <- 'Overall'

df.gad7 <- rbind(df.gad7.rm, df.gad7.all)

df.gadtab7 <- dfS.gad7[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']