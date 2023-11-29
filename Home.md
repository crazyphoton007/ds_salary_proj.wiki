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
    # Create a separate header table
    number_of_columns <- ncol(genadvPS)
    header_df <- data.frame(matrix(ncol = number_of_columns, nrow = 1))
    colnames(header_df) <- colnames(genadvPS)  # Make sure column names are the same
    header_df[1,1] <- title  # Place the title in the first cell

    # Combine the header and data table
    combined_table <- rbind(header_df, genadvPS)

    # Generating the table with specified styles
    kable(combined_table, row.names = FALSE, escape = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
      column_spec(1, width = "5em", border_left = TRUE) %>%
      column_spec(2, width = "4em") %>%
      column_spec(2:3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>%
      row_spec(0, bold = T, background = "myblue3")
  }
}
