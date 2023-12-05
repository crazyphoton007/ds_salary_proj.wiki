library(ggplot2)
library(dplyr)

# Simplified function to plot win rates
rm_winrate_protection_barplot <- function(data) {
  # Ensure all factor levels are present for each combination
  data <- data %>%
    complete(STAGE, MARKET, PROTECTION, CROP_TRAIT_TYPE_C, fill = list(win_rate = 0)) %>%
    mutate(STAGE = factor(STAGE, levels = unique(data$STAGE)),
           MARKET = factor(MARKET, levels = unique(data$MARKET)),
           PROTECTION = factor(PROTECTION, levels = unique(data$PROTECTION)),
           CROP_TRAIT_TYPE_C = factor(CROP_TRAIT_TYPE_C, levels = c("Tall", "Short")))
  
  # Create the bar plot
  p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = "dodge", width = 0.7) +
    geom_text(aes(label = win_rate), vjust = -0.3, size = 3, position = position_dodge(width = 0.7)) +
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
