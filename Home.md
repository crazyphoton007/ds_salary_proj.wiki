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
      booktabs = TRUE, 
      align = 'c',
      format = "latex",  # Change output to LaTeX for PDF document
      escape = FALSE  # Ensure that LaTeX commands are not escaped
    ) %>%
    kable_styling(
      font_size = 7,  # Adjust the font size as needed
      position = "center", 
      full_width = FALSE,  # Set to FALSE to make the table width only as wide as needed
      latex_options = c("hold_position")  # Keep the table in position
    ) %>%
    column_spec(1, bold = TRUE, border_right = TRUE)  # Bold first column with a right border

  # Add an outer border by adding LaTeX command to the table attribute
  # This uses the LaTeX package "arydshln" for dashed lines, which should be included in the header
  kable_output <- kable_output %>%
    add_header_above(c(" " = num_columns)) %>%  # A single header row spanning all columns
    add_latex_table_env(tabular = "\\begin{tabular}{|c|c|c|c|}\\hline", 
                        bottomrule = "\\hline \\end{tabular}")

  # Print the table
  print(kable_output)
}
