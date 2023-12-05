library(knitr)
library(kableExtra)

# Check if there are no rows
if (nrow(df.ordered) == 0) {
  print(paste("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", ")))
} else {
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

  # Check the total number of columns to add the header correctly
  num_columns <- ncol(df.ordered)
  header_groups <- c(" " = 1, "Group A" = 2, "Group B" = 1)  # Adjust the number of columns for each group to match the actual table
  if (num_columns == sum(header_groups)) {
    kable_output <- kable_output %>%
      add_header_above(header_groups)
  }

  # Apply column specification and row collapse
  kable_output %>%
    column_spec(2, width = "2cm") %>%  # Set specific width if needed
    collapse_rows(columns = 1:num_columns, valign = "top")  # Adjust to the actual number of columns
}
