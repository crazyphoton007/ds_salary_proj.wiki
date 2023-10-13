# Check if dataframe is empty
if (nrow(dataframe) == 0) {
    cat(paste0("No data available by product RM in ", current_year, ", number of location <= 10"))
} else { 
    # Generate summary from original_df
    summary_df <- original_df %>% 
      transmute(
        Prod_RM_Group = "Grand Total",
        yld_adv_sls = mean(Yield_Diff, na.rm = TRUE) %>% round(1),
        win_rate_sls = ((sum(Win_Lose) / n()) * 100) %>% round(1),
        data_points = n(),
        comparisons_won = sum(Win_Lose),
        num_of_locations = length(unique(BR_FIELD_NAME)),
        check_yield = mean(YIELD_H, na.rm = TRUE) %>% round(1)
      ) %>% distinct()
    
    # Combine the original and summary dataframes
    df <- rbind(dataframe, summary_df)
    
    # Rename and reorder columns
    column_names <- c("Product RM Group","Yield Advantage","Win Percentage",
                      "Num of Comparisons","Comparisons Won","Num of Locs","Check Yield")
    setnames(df, column_names)
    setcolorder(df, c(1,6,4,5,7,2,3))
    
    # Order the dataframe based on Product RM Group
    df <- df[order(df$`Product RM Group`), ]
    
    # Display the table
    kable(df, row.names = FALSE) %>% 
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", 
                                          full_width = FALSE, stripe_color = "gray")) %>%
      add_header_above(setNames(list(7), paste(current_year, "Product RM Group Data")), 
                       bold = TRUE, background = "myblue3") %>% 
      row_spec(0, bold = TRUE) %>% 
      row_spec(nrow(df), color = 'blue') %>%
      column_spec(2, width = "4.5em") %>%
      column_spec(3:4, width = "6.5em") %>%
      column_spec(5:6, width = "5em") %>%
      column_spec(1, width = "6em", border_left = TRUE) %>%
      column_spec(7, width = "5em", border_right = TRUE) 
}
