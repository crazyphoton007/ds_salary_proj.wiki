rm_yield_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = TRUE) {
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group))

  if (before_advancement) {
    if (nrow(data) == 0) {
      print(paste("No before advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data,
             aes(PRODUCT_STAGE_H, yield_delta_mean, label = round(yield_delta_mean, 1), fill = PROTECTION_H)) +
        geom_bar(stat = "identity", position = "dodge") +
        geom_text(aes(x = PRODUCT_STAGE_H, y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
                  position = position_dodge(width = 1), size = 3, color = "white") +
        coord_cartesian(ylim = ylim) +
        scale_fill_manual(name = "", values = c("ADVANCED_STAGE" = "deepskyblue", "PRODUCT_STAGE" = "olivedrab2")) +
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
  } else {
    if (nrow(data) == 0) {
      print(paste("No after advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      # Similar code block for the 'else' condition with the same theme and color scheme
    }
  }
}
