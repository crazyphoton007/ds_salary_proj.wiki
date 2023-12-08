rm_yield_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = TRUE) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))

  # Define colors with transparency
  protection_colors_transparent <- adjustcolor(c("CONV" = "#FFBD33", "Above+Below" = "#00A5CF", "Above" = "#29BF12"))
  
  plot_func <- function(data, aes_fill, aes_x) {
    ggplot(data = data, aes_string(x = aes_x, y = "yield_delta_mean", label = "round(yield_delta_mean, 1)", fill = aes_fill)) + 
      geom_bar(stat = "identity", position = "dodge", colour = "white", alpha = 0.7) +
      geom_text(aes(y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
                position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - (-0.8)) +
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(name = "", values = c("CONV" = "#FFBD33", "Above+Below" = "#00A5CF", "Above" = "#29BF12")) +
      facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
      labs(y = "", x = "") +
      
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
        axis.text.x = element_text(angle = 90, hjust = 1),
        plot.margin = unit(c(1, 1, 1, 1), "lines")
        
      )
  }

  if (before_advancement) {
    if (nrow(data) == 0) {
      print(paste("No before advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      plot_func(data, "PROTECTION_H", "PRODUCT_STAGE_H")
    }
  } else {
    if (nrow(data) == 0) {
      print(paste("No after advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      plot_func(data, "PROTECTION_H", "ADV_STATUS")
    }
  }
}