RM_table = function(dataframe, z, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)

  # Helper function to generate summary dataframe
  generate_summary <- function(include_moisture) {
    columns <- list(
      Prod_RM_Group = "Grand Total",
      yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
      win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
      data_points = n(),
      num_of_locations = length(unique(BR_FIELD_NAME)),
      check_yield = mean(YIELD_H, na.rm = T) %>% round(1)
    )

    if (include_moisture) {
      columns$moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1)
    } else {
      columns$comparisons_won = sum(Win_Lose)
    }

    original_df %>% transmute(!!!columns) %>% distinct()
  }

  # Check for empty dataframe
  if (nrow(dataframe) == 0) {
    cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10"))
    return(NULL)
  }

  # Bind the summary to the dataframe
  if (z == current_year) {
    df <- rbind(dataframe, generate_summary(TRUE))
    column_names <- c("Product RM Group", "Yield Advantage", "Win Percentage", 
                      "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
  } else {
    df <- rbind(dataframe, generate_summary(FALSE))
    column_names <- c("Product RM Group", "Yield Advantage", "Win Percentage", 
                      "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield")
  }

  # Rename and reorder columns
  setnames(df, column_names)
  setcolorder(df, c(1, 6, 4, 5, 7, 2, 3))
  last_row = nrow(df)
  df <- df[order(df$`Product RM Group`), ]

  # Display table
  kable(df, row.names = FALSE) %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position",
                                        full_width = F, stripe_color = "gray")) %>%
    add_header_above(setNames(list(7), paste(current_year, "Product RM Group Data")), 
                     bold = T, background = "myblue3") %>%
    row_spec(0, bold = T) %>% row_spec(last_row, color = 'blue') %>%
    column_spec(2, width = "4.5em") %>%
    column_spec(3:4, width = "6.5em") %>%
    column_spec(5:6, width = "5em") %>%
    column_spec(1, width = "6em", border_left = TRUE) %>%
    column_spec(7, width = "5em", border_right = TRUE)
}
