```{r}
# Check the country parameter
if (params$country == "usa") {

  dfS.gad2 <- copy(dfS.usa)

} else if (params$country == "canada") {

  dfS.gad2 <- copy(dfS.can)

}

# Common code for both USA and Canada
dfS.gad2 <- dfS.gad2 %>% 
  filter(CM_Trait_Matched_Flag == T)
 
df.gad2.rm <- dfS.gad2[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad2.all <- dfS.gad2[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad2.all$Prod_RM_Group <- 'Overall'

df.gad2 <- rbind(df.gad2.rm, df.gad2.all)

df.gadtab1 <- dfS.gad2[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']
