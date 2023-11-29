generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  # Sort dataframe by 'Prod_RM_Group'
  genadvPS <- dataframe[order(dataframe$Prod_RM_Group)]
  
  # Replace NA values with a blank space
  genadvPS[is.na(genadvPS)] <- ""

  # Rename specific columns
  setnames(genadvPS, old = c("Prod_RM_Group", "num_locations", "unique_comparisons", "num_comparisons"), 
           new = c("RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  
  # Checking if the dataframe is empty
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    # Generating the table with specified styles
    kable_output <- kable(genadvPS, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center")) 

    # Create a header with the title spanning all columns
    header_to_add <- setNames(rep(1, ncol(genadvPS)), title)
    
    # Add the header to the table
    kable_output <- kable_output %>%
      add_header_above(header = header_to_add) %>%
      column_spec(1, width = "5em", border_left = TRUE) %>%
      column_spec(2, width = "4em") %>%
      column_spec(3, width = "8em") %>%
      column_spec(4, width = "8em") %>%
      column_spec(5, width = "8em", border_right = TRUE) %>%
      row_spec(0, bold = T, background = "myblue3") # Make sure to adjust column specifications as needed

    print(kable_output)
  }
}
