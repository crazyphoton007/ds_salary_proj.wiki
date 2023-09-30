RM_table_year = function(dataframe, y, original_df){
  dataframe <- subset(dataframe, select = -comp_grp)
  
  five_years_range <- paste0(y-4, "-", y)
  
  if (y == current_year) {
    condition_check <- y
    colnames_check <- c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Moisture Delta","Num of Locs","Check Yield")
  } else {
    condition_check <- five_years_range
    colnames_check <- c("Product RM Group","Yield Advantage","Win Percentage","Num of Comparisons","Comparisons Won","Num of Locs","Check Yield")
  }
  
  if (nrow(dataframe) == 0) {
    cat(paste0("No data available by product RM in ", y, ", number of location <= 10"))
  } else if (nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == condition_check) {
    cat(paste("No data available by product RM in", condition_check, ", number of location <= 10"))
  } else {
    if (y == current_year) {
      add_cols <- transmute(
        Prod_RM_Group = "Grand Total",
        yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
        win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
        data_points= n(),
        moisture_adv_sls = mean(MST_Diff, na.rm = T) %>% round(1),
        comparisons_won = NA_real_,
        num_of_locations = length(unique(BR_FIELD_NAME)),
        check_yield = mean(YIELD_H, na.rm = T) %>% round(1)
      )
    } else {
      add_cols <- transmute(
        Prod_RM_Group = "Grand Total",
        yld_adv_sls = mean(Yield_Diff, na.rm = T) %>% round(1),
        win_rate_sls = ((sum(Win_Lose)/n())*100 )%>% round(1),
        data_points= n(),
        comparisons_won = sum(Win_Lose),
        moisture_adv_sls = NA_real_,
        num_of_locations = length(unique(BR_FIELD_NAME)),
        check_yield = mean(YIELD_H, na.rm = T) %>% round(1)
      )
    }
    df <- rbind(dataframe, add_cols %>% distinct())
    h1 <- paste(y, "Product RM Group Data", sep = " ")
    myheader <- c(h1 = 7)
    names(myheader) <- c(h1)
    setnames(df, colnames_check)
    setcolorder(df, c(1,6,4,5,7,2,3))
    last_row = nrow(df)
    df <- df[order(df$`Product RM Group`), ]
    kable(df, row.names = FALSE) %>% 
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
      add_header_above(header = myheader, bold = T, background = "myblue3") %>% 
      row_spec(0, bold = T) %>% row_spec(last_row, color = 'blue') %>%
      column_spec(2, width = "4.5em") %>%
      column_spec(3:4, width = "6.5em") %>%
      column_spec(5:6, width = "5em") %>%
      column_spec(1, width = "6em", border_left = TRUE) %>%
      column_spec(7, width = "5em", border_right = TRUE)
  }
}
