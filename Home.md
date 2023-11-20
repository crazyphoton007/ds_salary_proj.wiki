library(ggplot2)
library(dplyr)

# Assuming df_yield is already loaded and is the correct data frame.

df_yield_availability <- df_yield %>%
  select(c(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT)) %>%
  distinct() %>%
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE)),
    Bar_Color = if_else(EXP_STAGE_REF_ID == "PS3", "darkblue", "lightblue") # New column to determine bar color
  )

# Plot the table with appearance adjustments and one dark blue bar
yield_plot <- ggplot(data = df_yield_availability, aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT, fill = Bar_Color)) +
  geom_bar(stat = "identity", width = 0.7) +
  geom_text(aes(label = round(PLOT_HARVESTED_PCT, 1)), vjust = -0.3) +
  scale_y_continuous(breaks = seq(0, 90, 10), limits = c(0, 100)) +
  scale_fill_manual(values = c("lightblue", "darkblue")) + # Define manual colors for bars
  facet_wrap(~ MARKET, ncol = 1) +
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
    legend.position = "none" # Hide the legend
  ) +
  labs(y = "", x = "")

# Print the plot
print(yield_plot)
