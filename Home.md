SReg_table <- function(dataframe, p, original_df) {
  dataframe <- merge(df_SR_name, dataframe, by = "REGION_NAME")
  dataframe <- subset(dataframe, select = -c(comp_grp, REGION_NAME))

  # Function to compute the "Grand Total" row
  compute_grand_total <- function(df, columns) {
    df %>%
      transmute(
        SR_Name = "Grand Total",
        yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
        win_rate_sls = (sum(Win_Lose) / n() * 100) %>% round(1),
        data_points = n(),
        !!!columns,
        num_of_locations = length(unique(BR_FIELD_NAME)),
        check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
      ) %>%
      distinct()
  }

  if (p == current_year) {
    if (nrow(dataframe) == 0) {
      cat(paste0("No data available by product RM in ", p, ", number of location <= 10"))
    } else {
      columns = list(moisture_adv_sls = mean(MST_Diff, na.rm = TRUE) %>% round(1))
      dataframe <- rbind(dataframe, compute_grand_total(original_df, columns))
      dataframe <- dataframe[order(dataframe$SR_Name), ]

      setnames(dataframe, c("Sales Region", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield"))
      last_row = nrow(dataframe)
      kable(dataframe, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
        add_header_above(setNames(list(7), paste(current_year, "Sales Region Data")), bold = TRUE, background = "myblue3") %>%
        row_spec(0, bold = TRUE) %>%
        row_spec(last_row, color = 'blue') %>%
        column_spec(2, width = "4em") %>%
        column_spec(3:4, width = "6.5em") %>%
        column_spec(5, width = "3.5em") %>%
        column_spec(6, width = "5em") %>%
        column_spec(1, width = "8em", border_left = TRUE) %>%
        column_spec(7, width = "5em", border_right = TRUE)
    }
  } else {
    if (nrow(dataframe) == 0) {
      cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10"))
    } else {
      columns = list(comparisons_won = sum(Win_Lose))
      dataframe <- rbind(dataframe, compute_grand_total(original_df, columns))
      dataframe <- dataframe[order(dataframe$SR_Name), ]

      setnames(dataframe, c(paste0(current_year, " Sales Region"), "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield"))
      last_row = nrow(dataframe)
      kable(dataframe, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
        add_header_above(c("Sales Region Data" = 7), bold = TRUE, background = "myblue3") %>%
        row_spec(0, bold = TRUE) %>%
        row_spec(last_row, color = 'blue') %>%
        column_spec(2, width = "4em") %>%
        column_spec(3:4, width = "6.5em") %>%
        column_spec(5, width = "3.5em") %>%
        column_spec(6, width = "5em") %>%
        column_spec(1, width = "8em", border_left = TRUE) %>%
        column_spec(7, width = "5em", border_right = TRUE)
    }
  }
}
