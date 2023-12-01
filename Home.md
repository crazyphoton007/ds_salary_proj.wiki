library(ggplot2)
library(dplyr)

# Assuming df_yield is already loaded and contains the correct data for plotting.

# Preparing the data with necessary transformations
df_yield_availability <- df_yield %>%
  select(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT) %>%
  distinct() %>%
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE)),
    Check_Type = if_else(EXP_STAGE_REF_ID == "PS3", "Short Checks", "Tall Checks")
  ) %>%
  # Removing rows where Short Checks should not be plotted (i.e., value is 0)
  filter(!(Check_Type == "Short Checks" & PLOT_HARVESTED_PCT == 0))

# Plotting the data with ggplot2
yield_plot <- ggplot(data = df_yield_availability, aes(x = EXP_STAGE_REF_ID, y = PLOT_HARVESTED_PCT, fill = Check_Type)) +
  geom_bar(stat = "identity", position = "dodge", width = 0.7) +
  geom_text(aes(label = ifelse(PLOT_HARVESTED_PCT > 0, round(PLOT_HARVESTED_PCT, 1), '')), vjust = -0.3, position = position_dodge(width = 0.7)) +
  scale_fill_manual(values = c("Short Checks" = "lightblue", "Tall Checks" = "royalblue3")) +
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
    axis.text.x = element_text(margin = margin(t = 10)),
    axis.text.y = element_text(color = "black"),
    axis.ticks.x = element_blank(),
    axis.title = element_blank(),
    plot.margin = margin(5, 5, 5, 5),
    legend.position = "bottom"
  ) +
  labs(y = "", x = "")

# Print the plot
print(yield_plot)
