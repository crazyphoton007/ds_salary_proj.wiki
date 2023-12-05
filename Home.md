library(ggplot2)
library(dplyr)
library(data.table)

rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Create all combinations of factors to ensure a consistent bar width
  complete_data <- expand.grid(
    STAGE = unique(data$STAGE),
    CROP_TRAIT_TYPE_C = unique(data$CROP_TRAIT_TYPE_C),
    MARKET = unique(data$MARKET),
    PROTECTION = unique(data$PROTECTION),
    stringsAsFactors = FALSE # This ensures that our new data frame uses the same string handling as dplyr
  )
  
  # Join with original data to fill in missing combinations
  data <- right_join(complete_data, data, by = c("STAGE", "CROP_TRAIT_TYPE_C", "MARKET", "PROTECTION"))
  
  # Replace NA win_rates with 0
  data$win_rate[is.na(data$win_rate)] <- 0
  
  # Set the market levels and calculate win_rate
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      win_rate = round(win_rate * 100, 1)
    )
  
  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  # Plotting the data
  ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.8), width = 0.7) +
    geom_text(aes(label = win_rate, group = interaction(STAGE, CROP_TRAIT_TYPE_C)),
              position = position_dodge(width = 0.8), size = 3, vjust = -0.5) +
    coord_cartesian(ylim = ylim) +
    facet_wrap(~MARKET + PROTECTION, scales = "free_x", ncol = facet_ncol) +
    theme_minimal() +
    scale_fill_manual(values = c("Tall" = "#99FF66", "Short" = "#149A40")) +
    theme(
      strip.background = element_rect(fill = "lightgrey", colour = "black", size = 1),
      panel.background = element_rect(fill = "lightgrey"),
      panel.spacing = unit(1, "lines"),
      panel.grid.major = element_blank(),
      panel.grid.minor = element_blank(),
      panel.border = element_rect(colour = "black", fill = NA, size = 1)
    )
}

# Example usage:
# df_winrate_checks_protection_before <- ... # This should be your initial dataset
# rm_winrate_protection_barplot(data = df_winrate_checks_protection_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
#                               label_shift = 1, ylim = c(0, 100), facet_ncol = 2)
