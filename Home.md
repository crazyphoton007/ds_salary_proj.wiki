# Helper function to generate the table
generate_table_age <- function(df) {
  kable(df, row.names = FALSE) %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "hold_position", full_width = F, stripe_color = "gray")) %>%
    add_header_above(c("2023 Product Age Data" = 7), bold = T, background = "myblue3") %>%
    row_spec(0, bold = T) %>%
    column_spec(2:4, width = "6em") %>%
    column_spec(3, width = "7em") %>%
    column_spec(5:6, width = "5.5em") %>%
    column_spec(1, width = "3em", border_left = TRUE) %>%
    column_spec(7, width = "5em", border_right = TRUE)
}

# Main function for the table by age
Age_table <- function(dataframe) {
  dataframe <- subset(dataframe, PROJECTED_AGE_H != "", select = -comp_grp)

  if (nrow(dataframe) == 0) {
    cat("No data available by product age in 2023, number of location <= 10")
    return(NULL)
  }

  dataframe$PROJECTED_AGE_H <- as.factor(dataframe$PROJECTED_AGE_H)
  dataframe <- dataframe[order(dataframe$PROJECTED_AGE_H),]
  colnames(dataframe) <- c("Age", "Yield Advantage", "Win Percentage", "Num of Comparisons", "Moisture Delta", "Num of Locs", "Check Yield")
  dataframe <- dataframe[, c(1, 6, 4, 5, 7, 2, 3)]

  return(generate_table_age(dataframe))
}
