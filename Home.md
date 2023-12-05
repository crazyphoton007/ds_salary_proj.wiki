# First, ensure that df.ordered is available and has the expected structure
if (!exists("df.ordered") || !is.data.frame(df.ordered)) {
  stop("df.ordered does not exist or is not a data frame.")
}

# Check if df.ordered has any rows
if (nrow(df.ordered) == 0) {
  print(paste("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", ")))
} else {
  # Determine the number of columns in df.ordered
  num_cols <- ncol(df.ordered)

  # Generate the table with dynamic column specifications based on the number of columns
  kable_output <- kable(df.ordered, caption = "List of Products as Checks", booktabs = TRUE, align = 'c')

  # Apply column specifications for each column in the dataframe
  for (i in 1:num_cols) {
    kable_output <- kable_output %>% 
                    column_spec(i, bold = (i == 1), border_right = (i == num_cols))
  }

  # Apply additional styling
  kable_output %>%
    collapse_rows(columns = 1:num_cols, valign = "top") %>%
    kable_styling(bootstrap_options = c("striped"), position = "center", latex_options = "repeat_header")
}
