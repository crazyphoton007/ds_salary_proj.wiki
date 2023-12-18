rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, stages = c("PS1", "PS2", "PS2.5", "PS3", "PS4")) {
  # Define the stages you want to display
  desired_levels <- c("PS1", "PS2", "PS2.5", "PS3", "PS4")
  
  # Create all combinations of factors
  complete_data <- expand.grid(
    STAGE = desired_levels,
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )

  # Join with the main data and remove NAs
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET")) %>%
    filter(!is.na(STAGE), !is.na(MARKET))

  # Debugging print
  print("Data after join and NA removal:")
  print(head(data))

  # Replace NA win rates with 0 and round
  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)

  # Filter data to include only desired stages and market groups
  data <- data %>%
    filter(MARKET %in% rm_group, STAGE %in% desired_levels) %>%
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = stages)
    )

  # Debugging print
  print("Data after final filtering:")
  print(head(data))

  # Check if data is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }

  # Plotting code
  # [Remainder of the plotting code is unchanged]
  # ...
}
