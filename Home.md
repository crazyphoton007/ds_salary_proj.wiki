```{r table-chunk, results='asis', echo=FALSE}
library(knitr)
library(kableExtra)

# Check if there are no rows
if (nrow(df.ordered) == 0) {
  cat("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", "))
} else {
  # Generate the table for LaTeX output
  df.ordered %>%
    kable(
      caption = "List of Products as Checks",
      booktabs = TRUE, 
      align = 'c',
      format = "latex"  # Ensure output is set to LaTeX
    ) %>%
    kable_styling(
      position = "center", 
      full_width = FALSE, # Set to FALSE to make the table width only as wide as needed
      latex_options = c("striped", "hold_position") # hold_position to keep the table in place
    ) %>%
    add_header_above(c(" " = 1, "Group A" = 2, "Group B" = 1)) %>%
    column_spec(1, bold = TRUE, border_right = TRUE)  # Bold first column with a right border
    # Apply additional styling as needed...
}
