SReg_table <- function(dataframe, p, original_df) {
  dataframe <- merge(df_SR_name, dataframe, by = "REGION_NAME")
  dataframe <- subset(dataframe, select = -c(comp_grp, REGION_NAME))

  no_data_msg <- paste("No data available by sales region in", p, ", number of location <= 10")

  if (nrow(dataframe) == 0) {
      cat(no_data_msg)
      return()  # Exit the function if there's no data
  }

  if (p == current_year) {
    dataframe <- rbind(dataframe, original_df %>%
                        transmute(
                          SR_Name = "Grand Total",
                          yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
                          win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                          data_points = n(),
                          moisture_adv_sls = mean(MST_Diff, na.rm = TRUE) %>% round(1),
                          num_of_locations = length(unique(BR_FIELD_NAME)),
                          check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
                        ) %>% distinct())
      
    header_label <- paste(p, "Sales Region Data", sep = " ")
  } else {
    dataframe <- rbind(dataframe, original_df %>%
                        transmute(
                          SR_Name = "Grand Total",
                          yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
                          win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                          data_points = n(),
                          comparisons_won = sum(Win_Lose),
                          num_of_locations = length(unique(BR_FIELD_NAME)),
                          check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
                        ) %>% distinct())

    header_label <- "Sales Region Data"
  }

  # Rendering and output section
  setnames(dataframe, c("Sales Region", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield"))
  setcolorder(dataframe, c(1, 6, 4, 5, 7, 2, 3))
  last_row = nrow(dataframe)
  kable(dataframe, row.names = FALSE) %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
    add_header_above(c(header_label = 7), bold = TRUE, background = "myblue3") %>%
    row_spec(0, bold = TRUE) %>%
    row_spec(last_row, color = 'blue') %>%
    column_spec(2, width = "4em") %>%
    column_spec(3:4, width = "6.5em") %>%
    column_spec(5, width = "3.5em") %>%
    column_spec(6, width = "5em") %>%
    column_spec(1, width = "8em", border_left = TRUE) %>%
    column_spec(7, width = "5em", border_right = TRUE)
}

# To call the function with the current year:
SReg_table(df.reg.d.p, current_year, df.d.p)
