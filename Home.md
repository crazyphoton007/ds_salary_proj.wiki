library(ggplot2)
library(dplyr)
library(data.table)

rm_yield_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = TRUE) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))

  # Define colors with transparency
  protection_colors_transparent <- adjustcolor(c("CONV" = "#FFBD33", "Above+Below" = "#33FF57", "Above" = "#DBFF33"), alpha.f = 0.7)
  
  plot_func <- function(data, aes_fill, aes_x) {
    ggplot(data = data, aes_string(x = aes_x, y = "yield_delta_mean", label = "round(yield_delta_mean, 1)", fill = aes_fill)) + 
      geom_bar(stat = "identity", position = "dodge", colour = "white", alpha = 0.7) +
      geom_text(aes(y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
                position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - 1.2) +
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

# Example usage
# rm_yield_protection_barplot(data = your_dataframe, rm_group = your_rm_group, label_shift = your_label_shift, ylim = your_ylim, facet_ncol = your_facet_ncol, before_advancement = TRUE)
