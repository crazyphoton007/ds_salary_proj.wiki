For USA 

```{r fig.height=4,fig.width=5,fig.align="center"}
# us products tested in US only
dfS.all <- dfS.usa[Brand_Abbrev_C %in% c('PIO','SYN')]
dfS.all[,c('win_rate_sls') :=sum(Win_Lose)/length(Win_Lose)*100,by = c('Product_Stage_H','CM_Trait_H') ]
dfS.all <- unique(dfS.all[,list(win_rate_sls,Product_Stage_H,CM_Trait_H)])
gnad_plot <- generate_breeding_win_rate_by_protection(dfS.all) + ggtitle("Overall Soybean Win Rates vs All Competitors across All Traits Package")
print(gnad_plot)
```
For canada

```{r fig.height=4,fig.width=5,fig.align="center"}
dfS.all <- copy(dfS.can)
dfS.all[,c('win_rate_sls') :=sum(Win_Lose)/length(Win_Lose)*100,by = c('Product_Stage_H','CM_Trait_H') ]
dfS.all <- unique(dfS.all[,list(win_rate_sls,Product_Stage_H,CM_Trait_H)])
gnad_plot <- generate_breeding_win_rate_by_protection(dfS.all) + ggtitle("Overall Soybean Win Rates vs All Competitors across All Traits Package")
print(gnad_plot)
```

how to handle this situation as I have two rmd files and I want single file work dynamically