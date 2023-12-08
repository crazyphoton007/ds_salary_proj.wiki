rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = T) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(winrate = round(winrate*100,1))

  if (before_advancement) {
    if (nrow(data) == 0) {
      print(paste("No before advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data, aes(x = PRODUCT_STAGE_H, y = winrate, fill = PROTECTION_H)) + 
        geom_bar(stat = "identity", position = "dodge", colour = "white") +
        geom_text(aes(label = ifelse(winrate == 0, "", winrate)),
                  position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - (-0.4)) +
        coord_cartesian(ylim = ylim) +
        scale_fill_manual(name = "", values = c("CONV" = "#FFBD33", "Above+Below" = "#00A5CF", "Above" = "#29BF12")) +
        facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
        labs(y = "", x = "") +
        scale_x_discrete(expand = c(0, 0)) +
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
    }
  } else {
    # The block for 'after advancement' should be similarly adapted
  }
}
