# plot by product rm
RM_table <- function(dataframe, z, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)
 
  if (z == current_year) {
    if (nrow(dataframe) == 0) {
      cat(paste("No data available by product RM in", z, ", number of location <= 10"))
    } else { 
      df <- rbind(dataframe, original_df %>%
                  transmute(
                    Prod_RM_Group = "Grand Total",
                    yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
                    win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                    data_points = n(),
                    moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
                    num_of_locations = length(unique(BR_FIELD_NAME)),
                    check_yield = mean(YIELD_H, na.rm = T) %>% round(1)
                  ) %>%
                  distinct())
      setnames(df, c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield"))
      setcolorder(df, c(1, 6, 4, 5, 7, 2, 3))
      last_row = nrow(df)
      df <- df[order(df$`Product RM Group`)]
      kable(df, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
        add_header_above(c(paste(z, "Product RM Group Data") = 7), bold = T, background = "myblue3") %>%
        row_spec(0, bold = T) %>%
        row_spec(last_row, color = 'blue') %>%
        column_spec(2, width = "4.5em") %>%
        column_spec(3:4, width = "6.5em") %>%
        column_spec(5:6, width = "5em") %>%
        column_spec(1, width = "6em", border_left = TRUE) %>%
        column_spec(7, width = "5em", border_right = TRUE)
    }
  } else {
    if (nrow(dataframe) == 0) {
      cat(paste("No data available by product RM in", z, ", number of location <= 10"))
    } else { 
      df <- rbind(dataframe, original_df %>%
                  transmute(
                    Prod_RM_Group = "Grand Total",
                    yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
                    win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
                    data_points = n(),
                    comparisons_won = sum(Win_Lose),
                    num_of_locations = length(unique(BR_FIELD_NAME)),
                    check_yield = mean(YIELD_H, na.rm = T) %>% round(1)
                  ) %>%
                  distinct())
      setnames(df, c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield"))
      setcolorder(df, c(1, 6, 4, 5, 7, 2, 3))
      last_row = nrow(df)
      df <- df[order(df$`Product RM Group`)]
      kable(df, row.names = FALSE) %>%
        kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
        add_header_above(c(paste(z, "Product RM Group Data") = 7), bold = T, background = "myblue3") %>%
        row_spec(0, bold = T) %>%
        row_spec(last_row, color = 'blue') %>%
        column_spec(2, width = "4.5em") %>%
        column_spec(3:4, width = "6.5em") %>%
        column_spec(5:6, width = "5em") %>%
        column_spec(1, width = "6em", border_left = TRUE) %>%
        column_spec(7, width = "5em", border_right = TRUE)
    }
 
