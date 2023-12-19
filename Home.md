yield_plot <- ggplot(data = df_yield_availability, aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT, fill = EXP_STAGE_REF_ID)) +
  geom_bar(stat = "identity", position = "dodge", alpha = 0.7) +  # Adjusted bar aesthetics
  geom_text(aes(label = round(PLOT_HARVESTED_PCT, 1), 
                y = if_else(PLOT_HARVESTED_PCT >= 0, PLOT_HARVESTED_PCT + yield_y_label_shift, PLOT_HARVESTED_PCT - yield_y_label_shift)),
            position = position_dodge(width = 1), size = 5, color = "white", vjust = yield_y_label_shift - (-1.8)) +  # Adjusted text placement
  scale_y_continuous(breaks = seq(0, 90, 20), limits = c(0, 100)) +
  scale_fill_manual(
    values = c("PS3" = "#149A40", "PS4" = "#81CFEB"),  # Adjusted color scheme
    labels = c("PS3" = "Short Checks", "PS4" = "Tall Checks"),
    name = NULL
  ) +
  facet_wrap(~ MARKET, ncol = 2) +
  theme_minimal() +
  theme(
    legend.position = "bottom",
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
    strip.text = element_text(size = 16, face = "bold"),
    axis.text.y = element_text(color = "black"),
    axis.ticks.x = element_blank(),
    axis.title = element_blank()
  ) +
  labs(y = "", x = "")

# Make sure to define 'yield_y_label_shift' and 'yield_y_range' as they are used in the code
