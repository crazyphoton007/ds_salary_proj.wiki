rm_winrate_barplot(data = df_winrate_common_checks_before_after, rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)

rm_winrate_barplot(data = df_winrate_common_checks_before_after, rm_group = c("RM090", "RM085", "RM080", "RM075", "RM070"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)

rm_winrate_barplot(data = df_winrate_pioneer_before_after, rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2,
           stages = c("PS3", "PS4"))

rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, stages = c("PS1", "PS2", "PS2.5", "PS3", "PS4")) {
  # ... [existing setup code] ...

  # Calculate bar width dynamically
  calculate_bar_width <- function(group_data) {
    unique_stages <- length(unique(group_data$STAGE))
    max_stages <- length(stages)
    return(min(1, max_stages / unique_stages * 0.7))
  }

  # Plotting
  p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = before_after_stage)) +
    geom_bar(stat = "identity", position = "dodge", aes(width = calculate_bar_width(data)), alpha = 0.7) +
    # ... [rest of your ggplot code] ...

  print(p)
}
