```{r prepare_data}

# raw data
df <- data.table(s3read_using(FUN = read.csv,
                              stringsAsFactors = FALSE,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object =   "projects/nabd/commercial_report/NA_reports_2023/NA_Corn_P1_P4_Performance_Summary/Corn_H2H_2023_data/test_tall.csv"))

# df <- read.csv("/mnt/NA_Tall_Corn_P1_P4_Performance_Summary_BLUP_2023.csv")


df[, MARKET := factor(MARKET, levels = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095", "RM090", "RM085", "RM080", "RM075", "RM070"))]
df[, product_segment := ifelse(COUNTRY == "Canada", "Canada", product_segment)]
df[, ADV_STATUS := gsub("-*", "", ADV_STATUS)]
df[, RM_DIFF_LESS_2_FLAG := as.character(RM_DIFF_LESS_2_FLAG)]
df[, CM_Trait_Matched_Flag := as.character(CM_Trait_Matched_Flag)]


df_yield <- df[TRAIT_CODE == "GYLD_BE" &
                        TRIAL_TYPE == 'Tall' &
                        (EXP_STAGE_REF_ID %in% c("PS1", "PS2", "PS2.5") |
                         (EXP_STAGE_REF_ID %in% c("PS3", "PS4") & RM_DIFF_LESS_2_FLAG == 'TRUE' & CM_Trait_Matched_Flag == 'TRUE'))]
 
 
```
 
\pagebreak
 
# Percentage of Yield Data Availability by Market & Experiment Stage
 
```{r yield_availability, fig.height=9.5, fig.width=8}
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
  facet_wrap(~ MARKET, ncol = 3, drop = F) +
  labs(y = "",
      x = "")
       
```
 
\pagebreak
 
# Comparison With Common Checks With Yield Advantage & Win Rate
 
\vspace{-1em}
 
```{r common_checks_data}
# common checks data
df_common_checks <- df_yield %>% 
  filter(CHECK_TYPE == 'Common') %>% 
  select(MARKET, PRODUCT_STAGE_H, ADV_STATUS, PROTECTION_H, YIELD_ADVANTAGE, TRAIT_VALUE_DIFF, TOP_HEAD_FLAG)
#write.csv(df_common_checks, 'df_common_checks.csv')
```

## P3-P4 Standard Win Rate and Yield Advantage By Market & Stage Product Stage
 
\vspace{-1em} 
```{r standard_win_rate_common_checks_data}
# win rate
df_winrate_common_checks_before_toppct <- data.table(df_common_checks %>% 
  filter(TOP_HEAD_FLAG == 'TRUE' & PRODUCT_STAGE_H %in% c('PS3', 'PS4')) %>%
  group_by(MARKET, PRODUCT_STAGE_H) %>% 
  summarise(win_rate_before = mean(YIELD_ADVANTAGE)) %>% 
  ungroup())

stage.winrate.mean <- data.table(df_winrate_common_checks_before_toppct %>%
  group_by(PRODUCT_STAGE_H) %>%
  summarise(win_rate_mean = mean(win_rate_before)) %>%
 ungroup())

stage.winrate.mean[, MARKET := 'Overall']
setnames(stage.winrate.mean, 'win_rate_mean', 'win_rate_before')
df_winrate_common_checks_toppct_p3_p4 <- rbind(df_winrate_common_checks_before_toppct, stage.winrate.mean)
df_winrate_common_checks_toppct_p3_p4[, win_rate_before := round(win_rate_before*100,1)]
df_winrate_common_checks_toppct_p3_p4 <- df_winrate_common_checks_toppct_p3_p4 %>%
    mutate(
    MARKET = factor(MARKET, levels = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095",   "RM090",   "RM085",   "RM080",   "RM075", "RM070",  "Overall"))
  )

# yield delta
df_yield_common_checks_before_toppct <- data.table(df_common_checks %>%
  filter(TOP_HEAD_FLAG == 'TRUE' & PRODUCT_STAGE_H %in% c('PS3', 'PS4')) %>%
  group_by(MARKET, PRODUCT_STAGE_H) %>% 
  summarise(yield_delta_mean_before = mean(TRAIT_VALUE_DIFF)) %>% 
  ungroup())
stage.yld.mean <- data.table(df_yield_common_checks_before_toppct %>%
  group_by(PRODUCT_STAGE_H) %>%
  summarise(yld_delta_mean = mean(yield_delta_mean_before)) %>%
 ungroup())
stage.yld.mean[, MARKET := 'Overall']
setnames(stage.yld.mean, 'yld_delta_mean', 'yield_delta_mean_before')
df_yield_common_checks_toppct_p3_p4 <- rbind(df_yield_common_checks_before_toppct, stage.yld.mean)
df_yield_common_checks_toppct_p3_p4[, yield_delta_mean_before := round(yield_delta_mean_before,1)]
df_yield_common_checks_toppct_p3_p4 <- df_yield_common_checks_toppct_p3_p4 %>%
    mutate(
    MARKET = factor(MARKET, levels = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095",   "RM090",   "RM085",   "RM080",   "RM075",  "RM070", "Overall"))
  )
```
 
### Win Rate
 
\vspace{-1em}
```{r p3_p4_standard_win_rate_plot, fig.width=8, fig.height=9.5}
ggplot(data = df_winrate_common_checks_toppct_p3_p4,
       aes(MARKET, win_rate_before, label = win_rate_before, fill = PRODUCT_STAGE_H)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = MARKET, y = if_else(win_rate_before >= 0, win_rate_before + win_y_label_shift, win_rate_before - win_y_label_shift), label=win_rate_before),
      position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = win_y_range) + 
    scale_fill_manual(name = "",
                    values=c("PS3" = "#149A40", "PS4"= "#81CFEB")) + 
    facet_wrap(~ PRODUCT_STAGE_H, ncol = 1, drop = F) +
    labs(y = "",
       x = "") + 
    theme(
    legend.position = ("bottom")
  )
```



label: standard_win_rate_common_checks_data
`summarise()` regrouping output by 'MARKET' (override with `.groups` argument)
`summarise()` ungrouping output (override with `.groups` argument)
`summarise()` regrouping output by 'MARKET' (override with `.groups` argument)
`summarise()` ungrouping output (override with `.groups` argument)
  |..............                                                        |  20%
  ordinary text without R code

  |...............                                                       |  21%
label: p3_p4_standard_win_rate_plot (with options) 
List of 2
 $ fig.width : num 8
 $ fig.height: num 9.5

Quitting from lines 392-406 (Corn_Breeding_P1_P4_Pipeline_Performance_Summary.Rmd) 

Error in `combine_vars()`:
! Faceting variables must have at least one value
Backtrace:
  1. rmarkdown::render(...)
  2. knitr::knit(knit_input, knit_output, envir = envir, quiet = quiet)
  3. knitr:::process_file(text, output)
  6. knitr:::process_group.block(group)
  7. knitr:::call_block(x)
     ...
 28. layout$setup(data, plot$data, plot$plot_env)
 29. ggplot2 (local) f(..., self = self)
 30. self$facet$compute_layout(data, self$facet_params)
 31. ggplot2 (local) f(...)
 34. ggplot2::combine_vars(data, params$plot_env, vars, drop = params$drop)
Warning messages:
1: In do_once((if (is_R_CMD_check()) stop else warning)("The function xfun::isFALSE() will be deprecated in the future. Please ",  :
  The function xfun::isFALSE() will be deprecated in the future. Please consider using base::isFALSE(x) or identical(x, FALSE) instead.
2: In system("timedatectl", intern = TRUE) :
  running command 'timedatectl' had status 1
Execution halted
