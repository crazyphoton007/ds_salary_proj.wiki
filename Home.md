# Helper function to generate the table
generate_table_yr01 <- function(df) {
  kable(df, row.names = FALSE) %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
    add_header_above(c("Year 0 and 1 Product Data" = 8), bold = T, background = "myblue3") %>%
    row_spec(0, bold = T) %>%
    column_spec(2, width = "2.1em") %>%
    column_spec(3, width = "3.6em") %>%
    column_spec(7, width = "4.9em") %>%
    column_spec(6, width = "3.2em") %>%
    column_spec(4:5, width = "6.5em") %>%
    column_spec(1, width = "5.1em", border_left = TRUE) %>%
    column_spec(8, width = "5.6em", border_right = TRUE)
}

# Main function for the table by product rm and age
yr01_table <- function(dataframe) {
  dataframe <- subset(dataframe, select = -comp_grp)

  if (nrow(dataframe) == 0) {
    cat("No data available by product RM and product age 0, 1 in 2023,\n number of location <= 10")
    return(NULL)
  }

  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  dataframe <- dataframe[order(dataframe$Prod_RM_Group, dataframe$PROJECTED_AGE_H), ]
  
  colnames(dataframe) <- c("Prod RM Group", "Age", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
  dataframe <- dataframe[, c(1, 2, 7, 5, 6, 8, 3, 4)]

  return(generate_table_yr01(dataframe))
}
