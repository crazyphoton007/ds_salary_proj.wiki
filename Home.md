generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  # Ensure that 'data.table' and 'kableExtra' libraries are loaded
  # library(data.table)
  # library(kableExtra)
  
  # Sort dataframe by 'Prod_RM_Group'
  genadvPS <- dataframe[order(dataframe$Prod_RM_Group), .(
    `RM Group` = Prod_RM_Group,
    Locations = num_locations,
    `Unique Comparisons` = unique_comparisons,
    `Individual Comparisons` = num_comparisons
  ), with = FALSE]
  
  # Replace NA values with a blank space
  genadvPS[is.na(genadvPS)] <- ""

  # Checking if the dataframe is empty
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    # Generating the table with specified styles
    kable_output <- kable(genadvPS, row.names = FALSE, align = 'c') %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center"))

    # Define the header with 'colspan' directly
    header <- matrix(rep(title, ncol(genadvPS)))
    colnames(header) <- names(genadvPS)

    # Add the header to the table
    kable_output <- kable_output %>%
      add_header_above(header = header) %>%
      column_spec(1, width = "5em", border_left = TRUE) %>%
      column_spec(2, width = "4em") %>%
      column_spec(3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>%
      row_spec(0, bold = TRUE, background = "myblue3")

    return(kable_output)
  }
}
