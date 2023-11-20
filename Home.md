library(ggplot2)
library(dplyr)
library(data.table)

rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(win_rate = round(win_rate*100,1))
  
  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(
      STAGE = factor(STAGE, levels = c("PS3", "PS4")),
      Bar_Color = if_else(STAGE == "PS3", "royalblue3", "lightblue") # Assign colors based on the STAGE
    )
  
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    plot <- ggplot(data = data,
           aes(STAGE, win_rate, label = win_rate, fill = Bar_Color)) + 
      geom_bar(stat = "identity", width = 0.7, color = "black") +
      geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
                position = position_dodge(width = 0.7), size = 3.5, color = "black", check_overlap = TRUE) + # Adjust text position; check_overlap to avoid overlap
      coord_cartesian(ylim = ylim) + 
      scale_fill_manual(values = c("lightblue", "royalblue3")) +
      facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") + # Set scales to "free" if each facet should have independent axes
      theme_minimal(base_size = 14) +
      theme(
        strip.background = element_rect(fill = "white"),
        strip.text = element_text(size = 16, face = "bold"),
        panel.background = element_rect(fill = "white"),
        panel.grid.major.y = element_line(color = "grey90", size = 0.2),
        panel.grid.minor.y = element_blank(),
        panel.grid.major.x = element_blank(),
        axis.text.x = element_text(size = 12), # Adjust as needed
        axis.text.y = element_text(color = "black"),
        axis.ticks.x = element_blank(),
        axis.title = element_blank(),
        plot.margin = margin(5, 5, 5, 5),
        legend.position = "none"
      ) +
      labs(y = "", x = "")

    return(plot)
  }
}
