ggplot(data = df_yield_common_checks_toppct_p3_p4, aes(MARKET, yield_delta_mean_before, label = yield_delta_mean_before, fill = PRODUCT_STAGE_H)) + 
    geom_bar(stat = "identity", position = "dodge", alpha = 0.7) +
    geom_text(aes(x = MARKET, y = if_else(yield_delta_mean_before >= 0, yield_delta_mean_before + yield_y_label_shift, yield_delta_mean_before - yield_y_label_shift), label = yield_delta_mean_before),
              position = position_dodge(width = 1), size = 5, color = "white", vjust = yield_y_label_shift - (-1.8)) +
    coord_cartesian(ylim = yield_y_range) + 
    scale_fill_manual(name = "", values = c("PS3" = "#149A40", "PS4" = "#81CFEB")) + 
    facet_wrap(~ PRODUCT_STAGE_H, ncol = 1, drop = F) +
    labs(y = "", x = "") +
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
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )



df_yield_availability <- df_yield %>%
  select(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT) %>%
  distinct() %>%
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE))
    # Removed the Bar_Color line as it's no longer needed
  )

# Plot the table with appearance adjustments
yield_plot <- ggplot(data = df_yield_availability, aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT, fill = EXP_STAGE_REF_ID)) +
  geom_bar(stat = "identity", width = 0.98) +
  geom_text(aes(label = round(PLOT_HARVESTED_PCT, 1)), vjust = -0.3) +
  scale_y_continuous(breaks = seq(0, 90, 20), limits = c(0, 100)) +

  
  scale_fill_manual(
    values=c("PS3" = "#29BF12", "PS4" = "#00A5CF"),
    labels=c("PS3" = "Short Checks", "PS4" = "Tall Checks"),
    name = NULL
  ) +
  facet_wrap(~ MARKET, ncol = 2) +
  theme_minimal(base_size = 14) +
  theme(
    strip.background = element_rect(fill = "white"),
    strip.text = element_text(size = 16, face = "bold"),
    panel.background = element_rect(fill = "white"),
    panel.grid.major.y = element_line(color = "grey90", size = 0.2),
    panel.grid.minor.y = element_blank(),
    panel.grid.major.x = element_blank(),
    axis.text.x = element_blank(),
    axis.text.y = element_text(color = "black"),
    axis.ticks.x = element_blank(),
    axis.title = element_blank(),
    plot.margin = margin(5, 5, 5, 5),
    legend.position = "bottom"
  ) +
  labs(y = "", x = "")

# Display the plot
print(yield_plot)
