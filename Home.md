```{r}

if (params$country == "usa") {
    dfS.gad3 <- dfS.usa[CM_Trait_H == 'XF']
} else if (params$country == "can") {
    dfS.gad3 <- dfS.can[CM_Trait_H == 'XF']
} else {
    stop("Invalid country specified.")
}

df.gad3.rm <- dfS.gad3[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad3.all <- dfS.gad3[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad3.all$Prod_RM_Group <- 'Overall'

df.gad3 <- rbind(df.gad3.rm, df.gad3.all)

df.gadtab3 <- dfS.gad3[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']
