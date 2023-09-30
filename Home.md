# Helper function to generate the table
generate_table_rm <- function(df, header_name, column_names) {
  df <- df[order(df$`Product RM Group`), ]
  setnames(df, column_names)
  last_row <- nrow(df)

  table <- kable(df, row.names = FALSE) %>% 
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position"), full_width = F, stripe_color = "gray") %>%
    add_header_above(header_name, bold = T, background = "myblue3") %>% 
    row_spec(0, bold = T) %>% row_spec(last_row, color = 'blue') %>%
    column_spec(2, width = "4.5em") %>%
    column_spec(3:4, width = "6.5em") %>%
    column_spec(5:6, width = "5em") %>%
    column_spec(1, width = "6em", border_left = TRUE) %>%
    column_spec(7, width = "5em", border_right = TRUE)
  
  return(table)
}

# Main function for plotting by product rm
RM_table <- function(dataframe, z, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)

  if (nrow(dataframe) == 0) {
    cat(paste("No data available by product RM in", z, ", number of location <= 10"))
    return(NULL)
  }

  grand_total <- original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
      win_rate_sls = (sum(Win_Lose) / n() * 100) %>% round(1),
      data_points = n(),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
    ) %>% 
    distinct()
  
  dataframe <- rbind(dataframe, grand_total)
  
  if (z == 2023) {
    column_names <- c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
    header_name <- c("2023 Product RM Group Data" = 7)
  } else {
    grand_total$comparisons_won <- sum(Win_Lose)
    column_names <- c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield")
    header_name <- c("Product RM Group Data" = 7)
  }

  return(generate_table_rm(dataframe, header_name, column_names))
}
