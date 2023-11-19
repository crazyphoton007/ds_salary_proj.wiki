
This is the below error I'm getting 

Quitting from lines 303-329 (dynamic_short.Rmd) 
Error in parse(text = x, srcfile = src) : <text>:7:1: unexpected 'else'
6: }
7: else
   ^
Calls: <Anonymous> ... <Anonymous> -> parse_all -> parse_all.character -> parse
In addition: Warning message:
In do_once((if (is_R_CMD_check()) stop else warning)("The function xfun::isFALSE() will be deprecated in the future. Please ",  :
  The function xfun::isFALSE() will be deprecated in the future. Please consider using base::isFALSE(x) or identical(x, FALSE) instead.

Execution halted


if (params$data_input == "blup") {
  df_yield_to_use <- df_yield_blue
} else {
  df_yield_to_use <- df_yield
}


df_yield_availability <- df_yield_to_use %>% 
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
    