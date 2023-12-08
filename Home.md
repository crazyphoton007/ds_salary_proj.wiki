library(ggplot2)
library(dplyr)
library(data.table)

rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, stages = c("PS1", "PS2", "PS2.5", "PS3", "PS4")) {
  # Define the stages you want to display
  desired_levels <- stages

  # Create all combinations of factors, excluding 'ND2024'
  complete_data <- expand.grid(
    STAGE = desired_levels,
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )

  # Join with original data to fill in missing combinations
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))

  # Replace NA win_rate with 0 for plotting purposes and convert to percentage
  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)

  # Set factor levels
  data <- data.table(data)
  data[, MARKET := factor(MARKET, levels = rm_group)]
  data[, STAGE := factor(STAGE, levels = desired_levels)]

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }

  # Plotting the data with the specified appearance
  p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = before_after_stage)) +
    geom_bar(stat = "identity", position = "dodge", colour = "white", alpha = 0.7) +
    geom_text(aes(label = ifelse(win_rate == 0, "", win_rate)),
              position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - 1.2) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = adjustcolor(c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB"), alpha.f = 0.7)) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
    labs(y = "", x = "") +
    scale_x_discrete(breaks = desired_levels, expand = c(0, 0)) +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill = NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.background = element_rect(fill = "#00000080", colour = NA), 
      plot.background = element_rect(fill = "#00000080", colour = NA),
      panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
      panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1, color = "white"),
      axis.text.y = element_text(color = "white")
    )

  # Print the plot
  print(p)
}

# Example usage
# rm_winrate_barplot(data = your_dataframe, rm_group = your_rm_group, label_shift = your_label_shift, ylim = your_ylim, facet_ncol = your_facet_ncol)
