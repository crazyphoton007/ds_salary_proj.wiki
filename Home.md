rm_winrate_barplot(data = df_winrate_common_checks_before_after, rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)


rm_winrate_barplot(data = df_winrate_common_checks_before_after, rm_group = c("RM090", "RM085", "RM080", "RM075", "RM070"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)



rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, stages = c("PS1", "PS2", "PS2.5", "PS3", "PS4")) {
  # Define the stages you want to display
  desired_levels <- c("PS1", "PS2", "PS2.5", "PS3", "PS4")
  
   # Create all combinations of factors, excluding 'ND2024'
  complete_data <- expand.grid(
    STAGE = desired_levels,
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )
  

 
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))


  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)
  
 


  data <- data %>%
    filter(MARKET %in% rm_group, STAGE %in% desired_levels) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = stages)
    )


  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }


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


  print(p)
}