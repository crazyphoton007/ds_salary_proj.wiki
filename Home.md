For USA

```{r}
dfS.gad1 <- copy(dfS.usa)

df.gad.rm <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad.all <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad.all$Prod_RM_Group <- 'Overall'

df.gad <- rbind(df.gad.rm, df.gad.all)

df.gadtab <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']

```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot1 <- generate_breeding_yield_advantage_by_productRM(df.gad) + ggtitle("Soybean All Traits Product Performance vs All Competitors' across Traits")
print(gnad_plot1)
```

```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab, title = "All Traits vs All Competitors' across Traits")
```

For Canada

```{r}
dfS.gad1 <- copy(dfS.can)
df.gad.rm <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by=c('Prod_RM_Group','Product_Stage_H')]

# add overall average
df.gad.all <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Product_Stage_H']
df.gad.all$Prod_RM_Group <- 'Overall'

df.gad <- rbind(df.gad.rm, df.gad.all)

df.gadtab <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), num_locations = length(unique(FIELD_ID)), ind_comparisons = length(Yield_H), unique_comparisons = length(unique(paste(Product_H,Product_C)))), by='Prod_RM_Group']
```
 
```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot1 <- generate_breeding_yield_advantage_by_productRM(df.gad) + ggtitle("Soybean All Traits Product Performance vs All Competitors' across Traits")
print(gnad_plot1)
```

```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab, title = "All Traits vs All Competitors' across Traits")
```

Dynamic code

```{r}

if (params$country == "usa") {
    dfS.gad1 <- copy(dfS.usa)
} else if (params$country == "canada") {
    dfS.gad1 <- copy(dfS.can)
} else {
    stop("Invalid country specified.")
}

df.gad.rm <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), 
                          num_locations = length(unique(FIELD_ID)), 
                          ind_comparisons = length(Yield_H), 
                          unique_comparisons = length(unique(paste(Product_H,Product_C)))), 
                     by=c('Prod_RM_Group','Product_Stage_H')]

# Add overall average
df.gad.all <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), 
                           num_locations = length(unique(FIELD_ID)), 
                           ind_comparisons = length(Yield_H), 
                           unique_comparisons = length(unique(paste(Product_H,Product_C)))), 
                      by='Product_Stage_H']
df.gad.all$Prod_RM_Group <- 'Overall'

df.gad <- rbind(df.gad.rm, df.gad.all)

df.gadtab <- dfS.gad1[, .(yld_delta = mean(Yield_Diff), 
                          num_locations = length(unique(FIELD_ID)), 
                          ind_comparisons = length(Yield_H), 
                          unique_comparisons = length(unique(paste(Product_H,Product_C)))), 
                     by='Prod_RM_Group']


```



```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot1 <- generate_breeding_yield_advantage_by_productRM(df.gad) + ggtitle("Soybean All Traits Product Performance vs All Competitors' across Traits")
print(gnad_plot1)
```

```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gadtab, title = "All Traits vs All Competitors' across Traits", country = params$country)
```
