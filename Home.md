library(ggplot2)
library(dplyr)

# Your data processing steps here...
# Make sure df_yield is already defined in your environment before this step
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
    values=c("PS3" = "royalblue3", "PS4" = "lightblue"),
    labels=c("PS3" = "Tall Checks", "PS4" = "Short Checks")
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
