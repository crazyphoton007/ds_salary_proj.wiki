library(ggplot2)
library(dplyr)

# Function to plot win rates
rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Ensure that the data has all combinations of STAGE, MARKET, PROTECTION, and CROP_TRAIT_TYPE_C
  data_complete <- expand.grid(
    STAGE = unique(data$STAGE),
    MARKET = rm_group,
    PROTECTION = unique(data$PROTECTION),
    CROP_TRAIT_TYPE_C = unique(data$CROP_TRAIT_TYPE_C)
  )
  
  # Join with the original data to include all combinations, filling in missing combinations with 0
  data <- full_join(data_complete, data, by = c("STAGE", "MARKET", "PROTECTION", "CROP_TRAIT_TYPE_C")) %>%
    replace_na(list(win_rate = 0)) # Replace NA win_rate with 0

  # Plotting the data
  p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", width = 0.7) + # Fixed width for all bars
    geom_text(
      aes(label = win_rate, y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
      size = 3
    ) +
    coord_cartesian(ylim = ylim) +
    facet_grid(MARKET ~ PROTECTION, scales = "free", space = "free") +
    theme_minimal() +
    scale_fill_manual(values = c("Tall" = "#99FF66", "Short" = "#149A40")) +
    theme(
      strip.background = element_rect(fill = "white", colour = "black", size = 1),
      panel.background = element_rect(fill = "white"),
      panel.spacing = unit(1, "lines"),
      panel.grid.major = element_blank(),
      panel.grid.minor = element_blank(),
      panel.border = element_rect(colour = "black", fill = NA, size = 1),
      legend.position = "bottom"
    ) +
    labs(y = "Win Rate", x = "Stage")
  
  return(p)
}

