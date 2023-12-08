ggplot(data = df_yield_prodsegment_test_mean, mapping = aes(x = product_segment, y = TEST_MEAN, fill = product_segment)) +
  geom_boxplot(fatten = NULL, outlier.color = "white", outlier.shape = 16) +
  stat_summary(fun.y = mean, geom = "errorbar", aes(ymax = ..y.., ymin = ..y..),
               width = 0.75, size = 1, linetype = "solid") + 
  theme(
    legend.position = ("bottom"),
    legend.title = element_blank(),
    axis.title.x=element_blank(),
    axis.title.y=element_blank(),
    axis.text.x = element_text(angle = 30, hjust = 1)
  )