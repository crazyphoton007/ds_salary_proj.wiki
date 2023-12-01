library(ggplot2)
library(dplyr)
library(data.table)

rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Convert data to a data table for efficient operations
  setDT(data)
  
  # Ensure that MARKET and CROP_TRAIT_TYPE_C are factors with specified levels
  data[, MARKET := factor(MARKET, levels = rm_group)]
  data[, win_rate := round(as.numeric(win_rate) * 100, 1)]
  data[, CROP_TRAIT_TYPE_C := factor(CROP_TRAIT_TYPE_C, levels = c("Short", "Tall"))]
  
  # Create the STAGE factor with levels
  data[, STAGE := factor(STAGE, levels = c("PS3", "PS4"))]
  
  # Remove rows where win_rate is NA
  data <- data[!is.na(win_rate)]
  
  # Function to check if data is available for each combination within each MARKET
  check_data <- function(market, trait_type) {
    subset <- data[MARKET == market & CROP_TRAIT_TYPE_C == trait_type]
    return(nrow(subset) > 0)
  }
  
  # Go through each MARKET and set win_rate to NA where there is no data for a trait_type
  for (m in unique(data$MARKET)) {
    if (!check_data(m, "Short")) {
      data[MARKET == m & CROP_TRAIT_TYPE_C == "Short", win_rate := NA]
    }
    if (!check_data(m, "Tall")) {
      data[MARKET == m & CROP_TRAIT_TYPE_C == "Tall", win_rate := NA]
    }
  }
  
  # Now plot the data
  p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = "dodge", width = 0.98, na.rm = TRUE) +
    geom_text(aes(label = win_rate, y = if_else(!is.na(win_rate), win_rate + label_shift, win_rate)),
              position = position_dodge(width = 0.98), size = 3.5, color = "black", vjust = -0.3, na.rm = TRUE) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "",
                      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
                      values = c("Short" = "#00A5CF", "Tall" = "#29BF12")) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free_x", drop = TRUE) +
    labs(y = "", x = "") +
    theme_minimal(base_size = 14) +
    theme(
      strip.background = element_rect(fill = "white"),
      strip.text = element_text(size = 16, face = "bold"),
      panel.background = element_rect(fill = "white"),
      panel.grid.major.y = element_line(color = "grey90", size = 0.2),
      panel.grid.minor.y = element_blank(),
      panel.grid.major.x = element_blank(),
      axis.text.x = element_text(color = "black"),
      axis.text.y = element_text(color = "black"),
      axis.ticks.x = element_line(color = "black"),
      axis.title = element_blank(),
      plot.margin = margin(5, 5, 5, 5),
      legend.position = "bottom"
    )
  
  # Print the plot if data is available
  if (nrow(data) == 0) {
    message("No data available for the specified market group(s).")
  } else {
    print(p)
  }
}

# Example usage:
# rm_winrate_barplot(your_data_frame, c("RM100", "RM105", "RM110", "RM115"), 5, c(0, 100), 2)



library(ggplot2)
library(dplyr)

# Your original data frame: df_yield
# Make sure it contains the correct data for RM100 with Short check data as zero.

# Preparing the data with the necessary transformations
df_yield_availability <- df_yield %>%
  select(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT) %>%
  distinct() %>%
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE)),
    Bar_Color = case_when(
      PLOT_HARVESTED_PCT == 0 ~ NA, # Assign NA for zero values to avoid plotting the bar
      EXP_STAGE_REF_ID == "PS3" ~ "Short Checks", 
      TRUE ~ "Tall Checks"
    )
  )

# Plotting the data with ggplot2
yield_plot <- ggplot(data = df_yield_availability, aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT, fill = Bar_Color)) +
  geom_bar(stat = "identity", width = 0.98, na.rm = TRUE) + # na.rm = TRUE removes NA values from the plot
  geom_text(aes(label = ifelse(PLOT_HARVESTED_PCT > 0, round(PLOT_HARVESTED_PCT, 1), "")), vjust = -0.3) +
  scale_y_continuous(breaks = seq(0, 90, 20), limits = c(0, 100)) +
  scale_fill_manual(
    values = c("Short Checks" = "lightblue", "Tall Checks" = "royalblue3"),
    labels = c("Short Checks" = "Short Checks", "Tall Checks" = "Tall Checks")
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

# Print the plot
print(yield_plot)
