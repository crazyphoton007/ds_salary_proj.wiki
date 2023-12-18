rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, stages = c("PS1", "PS2", "PS2.5", "PS3", "PS4")) {
  # Define the stages you want to display
  desired_levels <- c("PS1", "PS2", "PS2.5", "PS3", "PS4")
  
  # Create all combinations of factors
  complete_data <- expand.grid(
    STAGE = desired_levels,
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )

  # Join with the main data
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))

  # Replace NA win rates with 0 and round
  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)

  # Filter data to include only desired stages and market groups, and exclude NAs in STAGE
  data <- data %>%
    filter(MARKET %in% rm_group, STAGE %in% desired_levels, !is.na(STAGE)) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = stages)
    )

  # Check if data is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }

  # Plotting code
  p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = before_after_stage)) +
    geom_bar(stat = "identity", position = "dodge", alpha = 0.7) +
    geom_text(aes(label = ifelse(win_rate == 0, "", win_rate)),
              position = position_dodge(width = 1), size = 4, color = "white", vjust = label_shift - 0.5) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = adjustcolor(c("ADVANCED_STAGE" = "deepskyblue", "PRODUCT_STAGE"= "olivedrab2"))) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
    labs(y = "", x = "") +
    scale_x_discrete(breaks = desired_levels, expand = c(0, 0)) +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill=NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.background = element_rect(fill = "#00000080", colour = NA), 
      plot.background = element_rect(fill = "#00000080", colour = NA), 
      panel.grid.major.y = element_line(color = "darkgray", size = 0.28),  
      panel.grid.minor.y = element_line(color = "darkgray", size = 0.10), 
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )

  # Print the plot
  print(p)
}
