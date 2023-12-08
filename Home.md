ggplot(data = df_yield_test_mean, mapping = aes(x = EXP_STAGE_REF_ID, y = TEST_MEAN, fill = EXP_STAGE_REF_ID)) +
  geom_boxplot(fatten = NULL) +
  stat_summary(fun.y = mean, geom = "errorbar", aes(ymax = ..y.., ymin = ..y..),
               width = 0.75, size = 1, linetype = "solid") + 
  facet_wrap(~ MARKET, ncol = 3) + 
  # theme(
  #   legend.position = ("bottom"),
  #   legend.title = element_blank(),
  #   axis.title.x=element_blank(),
  #   axis.title.y=element_blank()
  # )

labs(y = "", x = "") +
    theme_minimal() +
    theme(
      legend.position = ("bottom"),
      legend.title = element_blank(),
      panel.border = element_rect(colour = "black", fill = NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.background = element_rect(fill = "#00000080", colour = NA),
      plot.background = element_rect(fill = "#00000080", colour = NA),
      panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
      panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1),
      plot.margin = unit(c(1, 1, 1, 1), "lines"),
      
    )
