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
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(label = ifelse(yield_advantage == 0, "", round(yield_advantage, 1))),
              position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - 1.2) +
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
      panel.background = element_rect(fill = "#00000080", colour = NA), # Black and partially transparent panel background
      plot.background = element_rect(fill = "#00000080", colour = NA), # Black and partially transparent plot background
      panel.grid.major.y = element_line(color = "darkgray", size = 0.28),  # Darker horizontal lines
      panel.grid.minor.y = element_line(color = "darkgray", size = 0.10), # Darker horizontal lines

      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )

  # Print the plot
  print(p)
}

*********************************

rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol,  adv_stage = 'ND2024') {
  data <- data %>% 
  filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(win_rate = round(win_rate*100,1))
  
  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := ifelse(is.na(STAGE), 'ND2024', as.character(STAGE))]
  data <- data %>%
     mutate(
    STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", "ND2024"))
  )
  
  
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
       aes(STAGE, win_rate, label = win_rate, fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = STAGE, y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), label=win_rate),
      position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) + 
    scale_fill_manual(name = "",
                    values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
    labs(y = "",
       x = "") + 
    theme(
    legend.position = ("bottom")
  )
  }
  
}