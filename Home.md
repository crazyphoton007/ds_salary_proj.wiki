ggplot(data = df_yield_test_mean, mapping = aes(x = EXP_STAGE_REF_ID, y = TEST_MEAN, fill = EXP_STAGE_REF_ID)) +
  geom_boxplot(fatten = NULL) +
  stat_summary(fun.y = mean, geom = "errorbar", aes(ymax = ..y.., ymin = ..y..),
               width = 0.75, size = 1, linetype = "solid") + 
  facet_wrap(~ MARKET, ncol = 3) + 
  theme(
    legend.position = ("bottom"),
    legend.title = element_blank(),
    axis.title.x=element_blank(),
    axis.title.y=element_blank()
  )