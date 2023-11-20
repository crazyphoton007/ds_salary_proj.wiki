rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      win_rate = round(win_rate * 100, 1),
      Unique_Bar_Id = paste(MARKET, STAGE) # Assuming STAGE is unique per bar within MARKET
    )

  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data[, Unique_Bar_Id := as.character(Unique_Bar_Id)] # Make sure it's a character
  data <- data %>%
    mutate(
      STAGE = factor(STAGE, levels = c("PS3", "PS4")),
      Unique_Bar_Id = factor(Unique_Bar_Id) # Ensure this is a factor for coloring
    )

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    plot <- ggplot(data,
           aes(STAGE, win_rate, label = win_rate, fill = Unique_Bar_Id)) + 
      geom_bar(stat = "identity", width = 0.7, color = "black") +
      geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
                position = position_dodge(width = 0.7), size = 3.5, color = "black", check_overlap = TRUE) +
      coord_cartesian(ylim = ylim) + 
      scale_fill_manual(values = rainbow(length(unique(data$Unique_Bar_Id)))) + # Create a range of colors
      facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
      theme_minimal(base_size = 14) +
      # ... (rest of the theme customization)
      labs(y = "", x = "")

    return(plot)
  }
}
