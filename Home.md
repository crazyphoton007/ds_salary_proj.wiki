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