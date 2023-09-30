Quitting from lines 975-978 (integrated_file.Rmd) 
Error in rbindlist(l, use.names, fill, idcol) : 
  Item 2 has 8 columns, inconsistent with item 1 which has 7 columns. To fill missing columns use fill=TRUE.
In addition: Warning messages:
1: `panel.margin` is deprecated. Please use `panel.spacing` property instead 
2: `panel.margin` is deprecated. Please use `panel.spacing` property instead 
Error in rbindlist(l, use.names, fill, idcol) :
Item 2 has 8 columns, inconsistent with item 1 which has 7 columns. To fill missing columns use fill=TRUE.

RM_table_year(df.rm.d.p, current_year, df.d.p)
RM_table_year(df.rm.previous.d.p, current_year-1, df.previous.d.p)
RM_table_year(df.rm.five.years.d.p, paste0(current_year-4, "-", current_year), df.five.years.d.p)


# table by product rm across years
RM_table_year <- function(dataframe, y, original_df) {
  dataframe <- subset(dataframe, select = -comp_grp)
  
  five_years_range <- paste0(y-4, "-", y)  # Create a dynamic 5 year range string
  
  # No data message
  no_data_msg <- paste0("No data available by product RM in ", y, ", number of location <= 10")
  no_data_five_years_msg <- paste("No data available by product RM in", five_years_range, ", number of location <= 10")
  
  if (nrow(dataframe) == 0) {
    cat(no_data_msg)
  } else if (nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == five_years_range) {
    cat(no_data_five_years_msg)
  } else { 
    df <- rbind(dataframe, original_df %>%
      transmute(
        Prod_RM_Group = "Grand Total",
        yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
        win_rate_sls = ((sum(Win_Lose)/n())*100) %>% round(1),
        data_points = n(),
        moisture_adv_sls = ifelse(y == current_year, mean(MST_Diff, na.rm = TRUE) %>% round(1), NA),
        comparisons_won = ifelse(y != current_year, sum(Win_Lose), NA),
        num_of_locations = length(unique(BR_FIELD_NAME)),
        check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
      ) %>%
      distinct())
    
    h1 <- paste(y, "Product RM Group Data", sep = " ")
    myheader <- c(h1 = 7)
    names(myheader) <- c(h1)
    col_names <- ifelse(y == current_year,
                        c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield"),
                        c("Product RM Group", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Comparisons Won", "Num of Locs", "Check Yield"))
    
    setnames(df, col_names)
    setcolorder(df, c(1,6,4,5,7,2,3))
    last_row = nrow(df)
    df <- df[order(df$`Product RM Group`), ]
    
    kable(df, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = FALSE, stripe_color = "gray")) %>%
      add_header_above(header = myheader, bold = TRUE, background = "myblue3") %>%
      row_spec(0, bold = TRUE) %>%
      row_spec(last_row, color = 'blue') %>%
      column_spec(2, width = "4.5em") %>%
      column_spec(3:4, width = "6.5em") %>%
      column_spec(5:6, width = "5em") %>%
      column_spec(1, width = "6em", border_left = TRUE) %>%
      column_spec(7, width = "5em", border_right = TRUE) 
  }
}
