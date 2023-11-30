generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  # Select and rename specific columns
  genadvPS <- dataframe[, .(RM Group = Prod_RM_Group,
                            Locations = num_locations,
                            "Unique Comparisons" = unique_comparisons,
                            "Individual Comparisons" = num_comparisons)]
  
  # Replace NA values with a blank space
  genadvPS[is.na(genadvPS)] <- ""

  # Checking if the dataframe is empty
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    # Define the header. We'll create a vector with the title and the number of columns it should span.
    header <- setNames(c(title), paste0("colspan=", ncol(genadvPS)))

    # Generating the table with specified styles
    kable_output <- kable(genadvPS, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center")) %>%
      add_header_above(header = header) %>%
      column_spec(1, width = "5em", border_left = TRUE) %>%
      column_spec(2, width = "4em") %>%
      column_spec(3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>%
      row_spec(0, bold = T, background = "myblue3")

    print(kable_output)
  }
}
