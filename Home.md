rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Prepare data
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = c("PS3", "PS4")),
      win_rate = round(win_rate * 100, 1)
    )

  # Determine if we have both types of checks for each market
  check_presence <- data %>%
    group_by(MARKET) %>%
    summarise(both_checks = all(c("Short", "Tall") %in% CROP_TRAIT_TYPE_C)) %>%
    ungroup()

  # Merge back with the original data to have a both_checks column for all rows
  data <- merge(data, check_presence, by = "MARKET")

  # Plot
  ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_col(position = position_dodge(width = ifelse(data$both_checks, 0.9, 0)), width = 0.7) +
    geom_text(aes(label = win_rate, y = win_rate + label_shift), 
              position = position_dodge(width = ifelse(data$both_checks, 0.9, 0)), 
              size = 3.5, 
              color = "black", 
              vjust = -0.3) +
    facet_wrap(~ MARKET, ncol = facet_ncol) +
    scale_fill_manual(name = "",
                      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
                      values = c("Short" = "#00A5CF", "Tall" = "#29BF12")) +
    coord_cartesian(ylim = ylim) +
    labs(x = "", y = "") +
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
      axis.ticks.x = element_blank(),
      axis.title = element_blank(),
      legend.position = "bottom",
      plot.margin = margin(5, 5, 5, 5)
    )
}


*********

