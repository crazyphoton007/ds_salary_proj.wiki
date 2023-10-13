# Check if the year matches the current year
if (z == current_year) {
  
  # Handle cases where dataframe has no rows
  if (nrow(dataframe) == 0) {
    cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10"))
  } else {
    # Calculate grand total and append to the dataframe
    grand_total <- original_df %>%
      transmute(
        Prod_RM_Group = "Grand Total",
        yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
        win_rate_sls = (sum(Win_Lose) / n() * 100) %>% round(1),
        data_points = n(),
        moisture_adv_sls = mean(MST_Diff, na.rm = TRUE) %>% round(1),
        num_of_locations = length(unique(BR_FIELD_NAME)),
        check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
      ) %>%
      distinct()

    df <- rbind(dataframe, grand_total)
    
    # Rename columns and reorder them
    col_names <- c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield")
    df <- df %>%
      setNames(col_names) %>%
      select(col_names) %>%
      arrange(`Product RM Group`)

    last_row = nrow(df)

    # Display the table
    df %>%
      kable(row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position"), full_width = FALSE, stripe_color = "gray") %>%
      add_header_above(c(paste(current_year, "Product RM Group Data") = 7), bold = TRUE, background = "myblue3") %>%
      row_spec(0, bold = TRUE) %>%
      row_spec(last_row, color = 'blue') %>%
      column_spec(2, width = "4.5em") %>%
      column_spec(3:4, width = "6.5em") %>%
      column_spec(5:6, width = "5em") %>%
      column_spec(1, width = "6em", border_left = TRUE) %>%
      column_spec(7, width = "5em", border_right = TRUE) 
  }
}
