```{r}

if (params$country == "usa") {
    dfS.gad1 <- copy(dfS.usa)
} else if (params$country == "can") {
    dfS.gad1 <- copy(dfS.can)
} else {
    stop("Invalid country specified.")
}

# Function to calculate measures
calculate_measures <- function(data, by_cols) {
    data[, .(yld_delta = mean(Yield_Diff),
             num_locations = length(unique(FIELD_ID)),
             ind_comparisons = length(Yield_H),
             unique_comparisons = length(unique(paste(Product_H, Product_C)))
            ), by = by_cols]
}

# Apply function for different subsets of the data
df.gad.rm <- calculate_measures(dfS.gad1, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

df.gad.all <- calculate_measures(dfS.gad1, by_cols = 'Product_Stage_H')
df.gad.all$Prod_RM_Group <- 'Overall'

df.gadtab <- calculate_measures(dfS.gad1, by_cols = 'Prod_RM_Group')

# Combine data frames
df.gad <- rbind(df.gad.rm, df.gad.all)

```

```{r}
# Check the country parameter
if (params$country == "usa") {

  dfS.gad2 <- copy(dfS.usa)

} else if (params$country == "can") {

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

```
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

```



