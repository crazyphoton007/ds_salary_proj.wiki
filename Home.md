library(ggplot2)
library(dplyr)
library(data.table)

rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Define the stages you want to display
  desired_levels <- c("PS1", "PS2", "PS2.5", "PS3", "PS4")
  
  # Create all combinations of factors, excluding 'ND2024'
  complete_data <- expand.grid(
    STAGE = desired_levels,
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )
  
  # Join with original data to fill in missing combinations
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))
  
  # Replace NA yield_advantage with 0 for plotting purposes
  data$yield_advantage[is.na(data$yield_advantage)] <- 0

  # Filter out the rows where yield_advantage is zero and before_after_stage is 'ADVANCED_STAGE'
  # Assuming that 'before_after_stage' is a column in your dataframe
  data <- data %>%
    filter(!(yield_advantage == 0 & before_after_stage == 'ADVANCED_STAGE'))

  # Filter for the desired MARKET and set factor levels
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = desired_levels)
    )

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  # Plotting the data
  p <- ggplot(data = data, aes(x = STAGE, y = yield_advantage, label = round(yield_advantage, 1), fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(y = yield_advantage + label_shift), vjust = -0.3, size = 3, color = "black", position = position_dodge(width = 0.9)) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free_y") +
    labs(y = "", x = "") +
    scale_x_discrete(breaks = desired_levels) +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill=NA, size = 1),
      strip.background = element_rect(colour = "black", fill = NA),
      axis.text.x = element_text(angle = 90, hjust = 1),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )
  
  # Print the plot
  print(p)
}

# Example usage (Replace this with your actual data and parameters):
# rm_yield_barplot(data = your_data_frame, 
#                  rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"),
#                  label_shift = 2, 
#                  ylim = c(0, 30), 
#                  facet_ncol = 2)
