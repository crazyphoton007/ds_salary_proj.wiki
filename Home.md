dfS.gad <- dfS.usa[CM_Trait_Matched_Flag == T & Brand_Abbrev_C == 'PIO']
dfS.gad[,c('win_rate_sls') :=sum(Win_Lose)/length(Win_Lose)*100,by = c('Product_Stage_H','CM_Trait_H') ]
dfS.gad <- unique(dfS.gad[,list(win_rate_sls,Product_Stage_H,CM_Trait_H)])

gnad_plot <- generate_breeding_win_rate_by_protection(dfS.gad) + ggtitle("Overall Soybean Win Rates vs Pioneer within Similar Traits Package")
print(gnad_plot)

dfS.gad1 <- dfS.usa[BRAND_H != 'MSTECH']

df.gad.rm <- dfS.gad1[, .(win_rate =sum(Win_Lose)/length(Win_Lose)*100,
                            Bayer_products = length(unique(Product_H)),
                            Competitor_products = length(unique(Product_C)),
                            num_locations = length(unique(FIELD_ID)), 
                            num_comparisons = length(Yield_H), 
                            unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]
 
# add overall average
df.gad.all <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), 
                            win_rate =sum(Win_Lose)/length(Win_Lose)*100,
                            Bayer_products = length(unique(Product_H)),
                            Competitor_products = length(unique(Product_C)),
                            num_locations = length(unique(FIELD_ID)), 
                            num_comparisons = length(Yield_H), 
                            unique_comparisons = length(unique(paste(Product_H,Product_C)))),   by='Product_Stage_H']
df.gad.all$Prod_RM_Group <- 'Overall'