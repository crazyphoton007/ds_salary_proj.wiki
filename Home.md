library(ggplot2)
library(dplyr)
library(tidyr)

# Function to plot win rates with consistent bar widths
rm_winrate_protection_barplot <- function(data) {
  # Complete the dataset with all combinations of STAGE, MARKET, PROTECTION, and CROP_TRAIT_TYPE_C
  data <- data %>%
    complete(STAGE, MARKET, PROTECTION, CROP_TRAIT_TYPE_C, fill = list(win_rate = 0))

  # Create the bar plot
  p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.75), width = 0.3) +
    geom_text(aes(label = win_rate), vjust = -0.3, size = 3, position = position_dodge(width = 0.75)) +
    facet_grid(MARKET ~ PROTECTION) +
    scale_fill_manual(values = c("Tall" = "#99FF66", "Short" = "#149A40")) +
    theme_minimal() +
    theme(legend.position = "bottom") +
    labs(y = "Win Rate", x = "Stage")

  return(p)
}

# Example usage
# Assuming 'data' is your dataframe
p <- rm_winrate_protection_barplot(data)
print(p)
