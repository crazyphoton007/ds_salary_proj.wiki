rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    filter(!is.na(win_rate)) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4"))) %>%
    mutate(CROP_TRAIT_TYPE_C = factor(CROP_TRAIT_TYPE_C, levels = c("Short", "Tall")))

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    dodge <- position_dodge(width = 0.9)
    plot <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C, group = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = dodge, width = 0.45) +
      geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), label = win_rate),
                position = dodge, size = 3, color = "black") +
      coord_cartesian(ylim = ylim) +
      facet_grid(MARKET ~ PROTECTION) +
      theme_minimal() +
      scale_fill_manual(values = c("Short"="#99FF66", "Tall" = "#149A40")) +
      theme(strip.background = element_rect(fill = "white", colour = "black", size = 1),
            panel.background = element_rect(fill = "white"),
            panel.spacing = unit(1, "lines"),
            panel.grid.major = element_blank(),
            panel.grid.minor = element_blank(),
            panel.border = element_rect(colour = "black", fill=NA, size=1),
            legend.position = "bottom")
    return(plot)
  }
}
