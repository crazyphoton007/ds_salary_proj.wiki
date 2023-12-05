library(knitr)
library(kableExtra)

# Check if there are no rows
if (nrow(df.ordered) == 0) {
  print(paste("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", ")))
} else {
  # Count the number of columns in df.ordered
  num_columns <- ncol(df.ordered)
  
  # Generate the table
  kable_output <- df.ordered %>%
    kable(
      caption = "List of Products as Checks",
      booktabs = TRUE, 
      align = 'c',
      format = "html"  # Assuming output is HTML, change to "latex" if needed
    ) %>%
    kable_styling(
      bootstrap_options = c("striped", "hover", "condensed"),  # Additional options for styling
      position = "center", 
      full_width = FALSE  # Set to FALSE to make the table width only as wide as needed
    ) %>%
    column_spec(1, bold = TRUE, border_right = TRUE)  # Bold first column with a right border
  
  # Apply add_header_above only if the number of headers matches the number of columns
  if (num_columns == sum(c(" " = 1, "Group A" = 2, "Group B" = 2, "Group C" = 2))) {
    kable_output <- kable_output %>%
      add_header_above(c(" " = 1, "Group A" = 2, "Group B" = 2, "Group C" = 2))  # Adjust the numbers to match your column groups
  }
  
  kable_output %>%
    column_spec(2, width = "2cm") %>%  # Set specific width if needed
    collapse_rows(columns = 3:5, valign = "top")  # Adjust which columns to collapse and align to the top
}
