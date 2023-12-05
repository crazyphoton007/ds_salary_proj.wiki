rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
   # Filter data based on the market group
   data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>%
    mutate(win_rate = round(win_rate * 100, 1))

  # Convert data to data table and remove NA values
  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    # Create the bar plot with ggplot2
    ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C, group = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = "dodge") +
      geom_text(
        aes(
          x = STAGE, 
          y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), 
          label = win_rate
        ),
        position = position_dodge(width = 1), 
        size = 3, 
        color = "black"
      ) +
      coord_cartesian(ylim = ylim) +
      facet_grid(MARKET ~ PROTECTION) +
      theme_minimal() +
      scale_fill_manual(values = c("Tall" = "#99FF66", "Short" = "#149A40")) +
      theme(
        strip.background = element_rect(fill = "white", colour = "black", size = 1),
        panel.background = element_rect(fill = "white"),
        panel.spacing = unit(1, "lines"),
        panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(),
        panel.border = element_rect(colour = "black", fill = NA, size = 1),
        legend.position = "bottom"
      )
  }
}
