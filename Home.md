rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, stages = c("PS1", "PS2", "PS2.5", "PS3", "PS4"), adv_stage = 'ND2024') {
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

  # Filter for the desired MARKET and set factor levels
  data <- data %>%
    filter(MARKET %in% rm_group, STAGE %in% desired_levels) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = stages)
    )

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  category_colors_transparent <- adjustcolor(c("ADVANCED_STAGE" = "deepskyblue", "PRODUCT_STAGE"= "olivedrab2"), alpha.f = 0.7)

  # Plotting the data
  p <- ggplot(data = data, aes(x = STAGE, y = yield_advantage, fill = before_after_stage)) +
    # Invisible bars for spacing (all data, including zero values)
    geom_bar(aes(alpha = ifelse(yield_advantage == 0, 0, 1)), stat = "identity", position = "dodge", show.legend = FALSE) +
    # Visible bars for non-zero data
    geom_bar(data = data %>% filter(yield_advantage != 0), stat = "identity", colour = NA, position = "dodge") +
    geom_text(aes(label = ifelse(yield_advantage == 0, "", round(yield_advantage, 1))),
              position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - (-0.4)) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = c("ADVANCED_STAGE" = "deepskyblue", "PRODUCT_STAGE"= "olivedrab2")) +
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
