rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = TRUE) {
  # Prepare data with all combinations
  complete_data <- expand.grid(
    STAGE = unique(data$STAGE),
    PROTECTION_H = unique(data$PROTECTION_H),
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )

  # Left join with original data
  data <- left_join(complete_data, data, by = c("STAGE", "PROTECTION_H", "MARKET"))
  
  # Replace NA winrate with 0
  data$winrate[is.na(data$winrate)] <- 0
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(winrate = round(winrate*100,1))

  # Define colors with transparency
  protection_colors_transparent <- adjustcolor(c("CONV" = "#FFBD33", "Above+Below" = "#33FF57", "Above" = "#DBFF33"), alpha.f = 0.7)
  
  plot_func <- function(data, aes_x, aes_fill) {
    ggplot(data = data, aes_string(x = aes_x, y = "winrate", label = "winrate", fill = aes_fill)) + 
      geom_bar(stat = "identity", position = position_dodge(width = 0.7), colour = "white", alpha = 0.7, width = 0.7) +
      geom_text(aes(y = if_else(winrate >= 0, winrate + label_shift, winrate - label_shift)),
                position = position_dodge(width = 0.7), size = 3, color = "white", vjust = label_shift - 0.2) +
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
  }

  if (before_advancement) {
    if (nrow(data) == 0) {
      print(paste("No before advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      plot_func(data, "PRODUCT_STAGE_H", "PROTECTION_H")
    }
  } else {
    if (nrow(data) == 0) {
      print(paste("No after advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      plot_func(data, "ADV_STATUS", "PROTECTION_H")
    }
  }
}
