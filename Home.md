# Helper function to generate the table
generate_table <- function(dataframe, header_name, column_names) {
  dataframe <- dataframe[order(dataframe$SR_Name), ]
  setnames(dataframe, column_names)
  last_row <- nrow(dataframe)

  table <- kable(dataframe, row.names = FALSE) %>% 
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position"), full_width = F, stripe_color = "gray") %>%
    add_header_above(header_name, bold = T, background = "myblue3") %>% 
    row_spec(0, bold = T) %>%
    row_spec(last_row, color = 'blue') %>%
    column_spec(2, width = "4em") %>%
    column_spec(3:4, width = "6.5em") %>%
    column_spec(5, width = "3.5em") %>%
    column_spec(6, width = "5em") %>%
    column_spec(1, width = "8em", border_left = TRUE) %>%
    column_spec(7, width = "5em", border_right = TRUE)
  
  return(table)
}

# Main function for plotting by sales region
SReg_table <- function(dataframe, p, original_df) {
  dataframe <- merge(df_SR_name, dataframe, by = "REGION_NAME")
  dataframe <- subset(dataframe, select = -c(comp_grp, REGION_NAME))

  # Check if dataframe is empty
  if (nrow(dataframe) == 0) {
    cat(paste("No data available by sales region in", p, ", number of location <= 10"))
    return(NULL)
  }

  # Calculate grand total
  grand_total <- original_df %>% 
    transmute(
      SR_Name = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
      win_rate_sls = (sum(Win_Lose) / n() * 100) %>% round(1),
      data_points = n(),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
    ) %>% 
    distinct()

  if (p == 2023) {
    dataframe <- rbind(dataframe, grand_total)
    header_name <- c("2023 Sales Region Data" = 7)
    column_names <- c("Sales Region", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
    setcolorder(dataframe, c(1, 6, 4, 5, 7, 2, 3))
    return(generate_table(dataframe, header_name, column_names))
  } else {
    grand_total$comparisons_won <- sum(Win_Lose)
    dataframe <- rbind(dataframe, grand_total)
    header_name <- c("Sales Region Data" = 7)
    column_names <- c("Sales Region", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield")
    setcolorder(dataframe, c(1, 6, 4, 5, 7, 2, 3))
    return(generate_table(dataframe, header_name, column_names))
  }
}
