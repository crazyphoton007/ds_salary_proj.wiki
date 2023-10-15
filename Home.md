# Original code
gnad_plot <- ggplot(df1, aes(y = win_rate, x = Trait_Package, fill = Product_Stage_H, label = round(win_rate, 1))) +
  coord_cartesian(ylim = c(0, 80)) +
  geom_bar(stat = "identity", position = "dodge", width = 0.5, color = "gray") +
  geom_text(aes(x = Trait_Package, y = if_else(win_rate > 0, win_rate + 3, 3)),
            position = position_dodge(width = 0.5), size = 4, color = "black") +
  scale_fill_manual(name = "",
                    labels = c("PR" = "Product", "ND" = "New Deploy"),
                    values = c("PR" = "goldenrod2", "ND" = "lightgoldenrod2")) +
  ylab("% Win Rate") +
  geom_hline(yintercept = 0, size = 0.2) +
  ggtitle("Overall Win Rates vs Pioneer within Similar Trait Package") +
  theme_bw() +
  theme(strip.text.x = element_text(size = 5, face = "bold", color = "blue3"),
        legend.title = element_text(size = 10),
        legend.text = element_text(size = 10),
        legend.key.size = unit(1, 'lines'),
        legend.position = "bottom",
        axis.title.x = element_blank(),
        axis.text.x = element_text(angle = 0, size = 10, face = "bold"),
        plot.title = element_text(size = 10, face = "bold", color = "black", hjust = 0.5),
        plot.margin = unit(c(1, 1, 1, 1), "cm"),
        panel.margin = unit(c(.5, .5, .5, .5), "cm"),
        plot.background = element_rect(colour = "black", size = 0.5),
        axis.text.y = element_text(size = 10, face = "bold"),
        axis.title.y = element_text(size = 10, face = "bold"),
        panel.grid.major.x = element_blank(),
        panel.grid = element_line(colour = "gray", linetype = 2, size = 0.05))

print(gnad_plot)
