library(knitr)
library(kableExtra)

# Check if there are no rows
if (nrow(df.ordered) == 0) {
  cat("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", "))
} else {
  # Generate the table for LaTeX output
  kable_output <- df.ordered %>%
    kable(
      caption = "List of Products as Checks",
      booktabs = FALSE,  # Set to FALSE to allow for outer borders
      align = 'c',
      format = "latex"  # Change output to LaTeX for PDF document
    ) %>%
    kable_styling(
      font_size = 7,  # Adjust the font size as needed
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

  # Add a full outer border to the table
  kable_output <- kable_output %>%
    pack_rows(" ", 1, nrow(df.ordered))  # Dummy pack_rows to add the top border
  
  # Apply row_spec at the end to add the bottom border to the last row
  kable_output <- kable_output %>%
    row_spec(nrow(df.ordered), extra_latex_after = "\\hline")
  
  # Print the table
  print(kable_output)
}
