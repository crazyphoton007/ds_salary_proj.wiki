rm_yield_barplot <- function(data, rm_group, label_shift = 5, ylim, facet_ncol) { # ensure label_shift is defined with a default
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_delta_mean)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(
      STAGE = factor(STAGE, levels = c("PS3", "PS4")),
      label_pos = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift) # Adjusted label position
    )
  
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    plot <- ggplot(data = data, aes(STAGE, yield_delta_mean, fill = CROP_TRAIT_TYPE_C)) + 
      geom_bar(stat = "identity", position = "dodge", width = 0.98, color = "black") +
      geom_text(aes(y = label_pos, label = round(yield_delta_mean, 1)), 
                position = position_dodge(width = 0.7), 
                size = 3.5, 
                color = "black", 
                vjust = if_else(yield_delta_mean >= 0, -0.3, 2.5)) + # Increased vjust for negative values
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(values=c("lightblue", "royalblue3")) +
      facet_wrap(~ MARKET, ncol = facet_ncol) +
      labs(y = "", x = "") + 
      theme_minimal(base_size = 14) +
      theme(
        strip.background = element_rect(fill = "white"),
        strip.text = element_text(size = 16, face = "bold"),
        panel.background = element_rect(fill = "white"),
        panel.grid.major.y = element_line(color = "grey90", size = 0.2),
        panel.grid.minor.y = element_blank(),
        panel.grid.major.x = element_blank(),
        axis.text.x = element_text(color = "black"),
        axis.text.y = element_text(color = "black"),
        axis.ticks.x = element_line(color = "black"),
        axis.title = element_blank(),
        plot.margin = margin(5, 5, 5, 5),
        legend.position = "none"
      )
    print(plot)
  }
}
