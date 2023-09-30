# Helper function to generate the table
generate_table_rm_year <- function(df, header_name) {
  last_row <- nrow(df)
  df <- df[order(df$`Product RM Group`), ]

  table <- kable(df, row.names = FALSE) %>% 
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
    add_header_above(header = header_name, bold = T, background = "myblue3") %>% 
    row_spec(0, bold = T) %>% row_spec(last_row, color = 'blue') %>%
    column_spec(2, width = "4.5em") %>%
    column_spec(3:4, width = "6.5em") %>%
    column_spec(5:6, width = "5em") %>%
    column_spec(1, width = "6em", border_left = TRUE) %>%
    column_spec(7, width = "5em", border_right = TRUE)

  return(table)
}

# Main function for plotting by product rm across years
RM_table_year <- function(dataframe, y, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)

  if(nrow(dataframe) == 0 || (nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == "2019-2023")) {
    cat(paste0("No data available by product RM in ", y, ", number of location <= 10"))
    return(NULL)
  }

  columns_to_set_names <- c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
  if(y != 2023) {
    columns_to_set_names[5] <- "Comparisons Won"
  }

  grand_total <- original_df %>% 
    transmute(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
      win_rate_sls = (sum(Win_Lose) / n() * 100) %>% round(1),
      data_points = n(),
      moisture_adv_sls = ifelse(y == 2023, mean(MST_Diff, na.rm = TRUE), sum(Win_Lose)) %>% round(1),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
    ) %>% distinct()

  df <- rbind(dataframe, grand_total)
  setnames(df, columns_to_set_names)
  setcolorder(df, c(1,6,4,5,7,2,3))

  h1 <- paste(y, "Product RM Group Data", sep = " ")
  myheader <- c(h1 = 7)
  names(myheader) <- c(h1)

  return(generate_table_rm_year(df, myheader))
}
