library(ggplot2)
library(dplyr)
library(data.table)

rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = TRUE) {
  # Ensure that PRODUCT_STAGE_H is a column in 'data'
  if(!"PRODUCT_STAGE_H" %in% names(data)) {
    stop("Column 'PRODUCT_STAGE_H' not found in the data.")
  }

  # Define the stages you want to display
  stages <- unique(data$PRODUCT_STAGE_H)

  # Create all combinations of factors
  complete_data <- expand.grid(
    PRODUCT_STAGE_H = stages,
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )

  # Join with original data to fill in missing combinations
  data <- left_join(complete_data, data, by = c("PRODUCT_STAGE_H", "MARKET"))

  # Replace NA winrate with 0 for plotting purposes and convert to percentage
  data$winrate[is.na(data$winrate)] <- 0
  data$winrate <- round(data$winrate * 100, 1)

  # Set factor levels
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      PRODUCT_STAGE_H = factor(PRODUCT_STAGE_H, levels = stages)
    )

  # Define colors with transparency
  protection_colors_transparent <- adjustcolor(c("CONV" = "#FFBD33", "Above+Below" = "#33FF57", "Above" = "#DBFF33"), alpha.f = 0.7)

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }

  # Plotting the data
  p <- ggplot(data, aes(x = PRODUCT_STAGE_H, y = winrate, label = winrate, fill = PROTECTION_H)) +
    geom_bar(stat = "identity", position = "dodge", colour = "white", alpha = 0.7) +
    geom_text(aes(y = if_else(winrate >= 0, winrate + label_shift, winrate - label_shift)),
              position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - 0.2) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = protection_colors_transparent) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
    labs(y = "", x = "") +
    scale_x_discrete(expand = c(0, 0)) +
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
# rm_winrate_protection_barplot(data = your_dataframe, rm_group = your_rm_group, label_shift = your_label_shift, ylim = your_ylim, facet_ncol = your_facet_ncol, before_advancement = TRUE)
