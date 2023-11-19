\pagebreak
 
# Percentage of Yield Data Availability by Market & Experiment Stage
 
```{r yield_availability, fig.height=8, fig.width=8}
# generate yield data availability tables
df_yield_availability <- df_yield %>% 
  select(c(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT)) %>% 
  distinct() %>% 
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = T))
  )
# plot the table
ggplot(data = df_yield_availability,
       aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT, label = round(PLOT_HARVESTED_PCT, 1))) + 
  geom_bar(stat = "identity", fill = "#149A40") +
  geom_text(aes(x = EXP_STAGE_REF_ID, y = PLOT_HARVESTED_PCT + 3)) +
  scale_y_continuous(breaks=seq(0, 90, 30), limits=c(0, 100)) +
  facet_wrap(~ MARKET, ncol = 2, drop = F) +
  labs(y = "",
      x = "")
       
```
 
\pagebreak
<center>
# Comparison with Checks for Win Rate and Yield Advantage
</center>

 
```{r checks_data}

df_yield.unique <- df_yield[TRAIT_CODE == "GYLD_BE", list(MARKET, FIELD_UNIQUE_ID, PRODUCT_STAGE_H, ADV_STATUS, PEDIGREE_NON_RIB_H, PEDIGREE_NON_RIB_C, CROP_TRAIT_TYPE_C, YIELD_ADVANTAGE, TRAIT_VALUE_DIFF)]
setkey(df_yield.unique, NULL)
df_yield.unique <- unique(df_yield.unique)

df_winrate_checks_before <- df_yield.unique[ , .(win_rate = mean(YIELD_ADVANTAGE)), by = c('MARKET', 'PRODUCT_STAGE_H', 'CROP_TRAIT_TYPE_C')]
df_winrate_checks_after <- df_yield.unique[ADV_STATUS %in% c('PS3', 'PS4'), .(win_rate = mean(YIELD_ADVANTAGE)), by = c('MARKET', 'ADV_STATUS', 'CROP_TRAIT_TYPE_C')]
setnames(df_winrate_checks_before, 'PRODUCT_STAGE_H', 'STAGE')
setnames(df_winrate_checks_after, 'ADV_STATUS', 'STAGE')
 
 
df_yield_checks_before <- df_yield.unique[ , .(yield_delta_mean = mean(TRAIT_VALUE_DIFF)), by = c('MARKET', 'PRODUCT_STAGE_H', 'CROP_TRAIT_TYPE_C')]
df_yield_checks_after <- df_yield.unique[ADV_STATUS %in% c('PS2', 'PS2.5', 'PS3', 'PS4'), .(yield_delta_mean = mean(TRAIT_VALUE_DIFF)), by = c('MARKET', 'ADV_STATUS', 'CROP_TRAIT_TYPE_C')]
setnames(df_yield_checks_before, 'PRODUCT_STAGE_H', 'STAGE')
setnames(df_yield_checks_after, 'ADV_STATUS', 'STAGE')
 
 
```
<center>
## Before Advacement: P3-P4 By Market & Experiment Stage
 
 
### Before Advacement - Win Rate(%)
</center>
```{r rm_winrate_barplot_before, fig.width=8, fig.height=4.5}
rm_winrate_barplot(data = df_winrate_checks_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)
```
 

 
<center>
#### Before Advacement - Yield Advantage(Bu/Acre)
</center>

 
```{r rm_yield_barplot_before, fig.width=8, fig.height=4.5}
rm_yield_barplot(data = df_yield_checks_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = yield_y_label_shift,
           ylim = yield_y_range,
           facet_ncol = 2)
```
 
\pagebreak 
## After Advacement: P3-P4 By Market & Avanced Stage
 
\vspace{-1em}
 
### After Advacement - Win Rate(%)
```{r rm_winrate_barplot_after, fig.width=8, fig.height=4.5}
rm_winrate_barplot(data = df_winrate_checks_after, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)
```
 

### After Advacement - Yield Advantage(Bu/Acre)
 
\vspace{-0.5em}
 
```{r rm_yield_barplot_after, fig.width=8, fig.height=4.5}
rm_yield_barplot(data = df_yield_checks_after, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = yield_y_label_shift,
           ylim = yield_y_range,
           facet_ncol = 2)
```
 
\pagebreak  
# Comparison with Checks for Win Rate and Yield Advantage by Commrcial Trait Package
```{r protection_data}
df_yield.protection.unique <- df_yield[TRAIT_CODE == "GYLD_BE" & PROTECTION_H == PROTECTION_C, list(MARKET, FIELD_UNIQUE_ID, PRODUCT_STAGE_H, ADV_STATUS, PEDIGREE_NON_RIB_H, PEDIGREE_NON_RIB_C, CROP_TRAIT_TYPE_C, PROTECTION_H, YIELD_ADVANTAGE, TRAIT_VALUE_DIFF)]
setkey(df_yield.protection.unique, NULL)
df_yield.protection.unique <- unique(df_yield.protection.unique)

df_winrate_checks_protection_before <- df_yield.protection.unique[ , .(win_rate = mean(YIELD_ADVANTAGE)), by = c('MARKET', 'PRODUCT_STAGE_H', 'CROP_TRAIT_TYPE_C', 'PROTECTION_H')]
df_winrate_checks_protection_after <- df_yield.protection.unique[ADV_STATUS %in% c('PS3', 'PS4'), .(win_rate = mean(YIELD_ADVANTAGE)), by = c('MARKET', 'ADV_STATUS', 'CROP_TRAIT_TYPE_C', 'PROTECTION_H')]
setnames(df_winrate_checks_protection_before, c('PRODUCT_STAGE_H', 'PROTECTION_H'), c('STAGE', 'PROTECTION'))
setnames(df_winrate_checks_protection_after, c('ADV_STATUS', 'PROTECTION_H'), c('STAGE', 'PROTECTION'))
 
df_yield_checks_protection_before <- df_yield.protection.unique[ , .(yield_delta_mean = mean(TRAIT_VALUE_DIFF)), by = c('MARKET', 'PRODUCT_STAGE_H', 'CROP_TRAIT_TYPE_C', 'PROTECTION_H')]
df_yield_checks_protection_after <- df_yield.protection.unique[ADV_STATUS %in% c('PS2', 'PS2.5', 'PS3', 'PS4'), .(yield_delta_mean = mean(TRAIT_VALUE_DIFF)), by = c('MARKET', 'ADV_STATUS', 'CROP_TRAIT_TYPE_C', 'PROTECTION_H')]
setnames(df_yield_checks_protection_before,  c('PRODUCT_STAGE_H', 'PROTECTION_H'), c('STAGE', 'PROTECTION'))
setnames(df_yield_checks_protection_after, c('ADV_STATUS', 'PROTECTION_H'), c('STAGE', 'PROTECTION'))

```
<center>
## Before Advacement: P3-P4 By Market, Experiment Stage & Protection
 

 
### Before Advacement - Win Rate(%)
</center>
```{r rm_winrate_protection_barplot_before, fig.width=8, fig.height=4.0}
rm_winrate_protection_barplot(data = df_winrate_checks_protection_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = win_y_label_shift,
           
           ylim = win_y_range,
           facet_ncol = 2)
```
 
