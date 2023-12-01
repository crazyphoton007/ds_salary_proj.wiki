library(ggplot2)
library(dplyr)

# Assuming df_yield is your dataframe and it has been loaded correctly.

# Preparing the data with necessary transformations
df_yield_availability <- df_yield %>%
  select(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT) %>%
  distinct() %>%
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE)),
    # Assign color based on EXP_STAGE_REF_ID, with a check for zero values
    Bar_Color = if_else(EXP_STAGE_REF_ID == "PS3" & PLOT_HARVESTED_PCT > 0, "Short Checks", 
                        if_else(EXP_STAGE_REF_ID == "PS4" & PLOT_HARVESTED_PCT > 0, "Tall Checks", "No Checks"))
  )

# Filtering out the 'No Checks' to not plot them
df_yield_availability <- df_yield_availability %>%
  filter(Bar_Color != "No Checks")

# Plotting the data with ggplot2
yield_plot <- ggplot(data = df_yield_availability, aes(x = EXP_STAGE_REF_ID, y = PLOT_HARVESTED_PCT, fill = Bar_Color)) +
  geom_bar(stat = "identity", width = 0.98) +
  geom_text(aes(label = ifelse(PLOT_HARVESTED_PCT > 0, round(PLOT_HARVESTED_PCT, 1), '')), vjust = -0.3) +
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
    axis.text.x = element_blank(),
    axis.text.y = element_text(color = "black"),
    axis.ticks.x = element_blank(),
    axis.title = element_blank(),
    plot.margin = margin(5, 5, 5, 5),
    legend.position = "bottom"
  ) +
  labs(y = "", x = "")

# Print the plot
print(yield_plot)
