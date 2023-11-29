generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  # Sort dataframe by 'Prod_RM_Group' and remove the second column
  genadvPS <- dataframe[order(dataframe$Prod_RM_Group), -2, with = FALSE]

  # Replace NA values in columns 2 to 4 with a blank space
  genadvPS[, 2:4][is.na(genadvPS[, 2:4])] <- " "

  # Rename specific columns
  old_names_to_change <- c("Prod_RM_Group", "num_locations", "unique_comparisons", "num_comparisons")
  new_names <- c("RM Group", "Locations", "Unique Comparisons", "Individual Comparisons")
  setnames(genadvPS, old = old_names_to_change, new = new_names)

  # Checking if the dataframe is empty
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    # Generating the table with specified styles
    # Modify this part to match the actual number of columns in your table
    number_of_columns <- ncol(genadvPS)
    my_header <- setNames(rep(1, number_of_columns), title)

    kable(genadvPS, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
      add_header_above(header = my_header, bold = T, background = "myblue3") %>%
      column_spec(1, width = "5em", border_left = TRUE) %>%
      column_spec(2, width = "4em") %>%
      column_spec(2:3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>%
      row_spec(0, bold = T)
  }
}
