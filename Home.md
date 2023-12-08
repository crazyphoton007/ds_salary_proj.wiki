library(ggplot2)
library(dplyr)
library(data.table)

rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # Create all combinations of factors
  complete_data <- expand.grid(
    STAGE = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage),
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )

  # Join with original data
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))

  # Replace NA values with 0 for win_rate and convert win_rate to percentage
  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)

  # Convert to data.table and set factor levels
  data <- data.table(data)
  data[, MARKET := factor(MARKET, levels = rm_group)]
  data[, STAGE := factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage))]

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }

  # Plotting the data
  p <- ggplot(data, aes(x = STAGE, y = win_rate, label = win_rate, fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
              position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE" = "#81CFEB")) +
    facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
    labs(y = "", x = "") +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill = NA),
      strip.background = element_rect(colour = "black", fill = NA),
      axis.text.x = element_text(angle = 90, hjust = 1)
    )

  # Print the plot
  print(p)
}

# Example usage
# rm_winrate_barplot(data = your_dataframe, rm_group = your_rm_group, label_shift = your_label_shift, ylim = your_ylim, facet_ncol = your_facet_ncol)
