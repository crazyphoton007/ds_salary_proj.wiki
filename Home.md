library(ggplot2)
library(dplyr)

# Assuming df_yield is already loaded and contains the data for plotting.
# It should have columns: MARKET, EXP_STAGE_REF_ID, and PLOT_HARVESTED_PCT

# Preparing the data with the necessary transformations
df_yield_availability <- df_yield %>%
  select(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT) %>%
  distinct() %>%
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE))
  )

# Plotting the data with ggplot2
yield_plot <- ggplot(data = df_yield_availability, aes(x = EXP_STAGE_REF_ID, y = PLOT_HARVESTED_PCT)) +
  geom_bar(stat = "identity", width = 0.98, aes(fill = EXP_STAGE_REF_ID)) +
  geom_text(aes(label = ifelse(PLOT_HARVESTED_PCT > 0, round(PLOT_HARVESTED_PCT, 1), '')), vjust = -0.3) +
  scale_fill_manual(values = c("PS3" = "lightblue", "PS4" = "royalblue3")) +
  scale_y_continuous(breaks = seq(0, 90, 20), limits = c(0, 100)) +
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
  labs(y = "", x = "") +
  guides(fill=guide_legend(title="Stage Ref", labels=c("PS3" = "Short Checks", "PS4" = "Tall Checks")))

# Print the plot
print(yield_plot)
