library(ggplot2)
library(dplyr)
library(data.table)

rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Prepare the data by filtering and mutating as needed
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>%
    mutate(win_rate = round(win_rate * 100, 1))

  # Convert the data to a data table and ensure there are no NA win_rate values
  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  # Filter out 'Short Checks' for RM100 if it is missing
  data <- data %>% 
    group_by(MARKET, CROP_TRAIT_TYPE_C) %>% 
    filter(!(MARKET == "RM100" & CROP_TRAIT_TYPE_C == "Short" & all(is.na(win_rate))))

  # If after filtering there is no data left, exit the function
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }

  # Continue with the plotting
  p <- ggplot(data = data,
         aes(x = STAGE, y = win_rate, label = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = "dodge", width = 0.98) +
    geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
              position = position_dodge(width = 0.7), size = 3.5, color = "black", vjust = -0.3) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "",
                      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
                      values = c("Short" = "#00A5CF", "Tall" = "#29BF12")) +
    facet_wrap(~MARKET, ncol = facet_ncol) +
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

  # Print the plot
  print(p)
}

# Assuming df_winrate_checks_before is your dataset
# You should define win_y_label_shift and win_y_range before calling the function
# Example call to the function:
# rm_winrate_barplot(df_winrate_checks_before, c("RM115", "RM110", "RM105", "RM100"), label_shift = 5, ylim = c(0, 80), facet_ncol = 2)
