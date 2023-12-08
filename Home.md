ggplot(data = df_moisture_prodsegment_test_mean, mapping = aes(x = product_segment, y = TEST_MEAN, fill = product_segment)) +
  geom_boxplot(fatten = NULL, outlier.color = "white", outlier.shape = 16, colour = "white") +
  stat_summary(fun.y = mean, geom = "errorbar", aes(ymax = ..y.., ymin = ..y..),
               width = 0.75, size = 1, linetype = "solid", color = "white") + 
  theme_minimal() +
  theme(
    legend.position = "bottom",
    legend.title = element_blank(),
    axis.title.x = element_blank(),
    axis.title.y = element_blank(),
    axis.text.x = element_text(angle = 30, hjust = 1),
    panel.border = element_rect(colour = "black", fill = NA),
    strip.background = element_rect(colour = "black", fill = NA),
    panel.background = element_rect(fill = "#00000080", colour = NA),
    plot.background = element_rect(fill = "#00000080", colour = NA),
    panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
    panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
    panel.grid.major.x = element_blank(),
    panel.grid.minor.x = element_blank(),
    plot.margin = unit(c(1, 1, 1, 1), "lines")
  )
