# Removing unnecessary column from the dataset
df3t <- subset(df3t, select = -adv)

# Renaming columns in the dataset
setnames(df3t, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))

# Checking if the dataset is empty, if yes display a message, else render a table
if (nrow(df3t) == 0) {
  cat("No data available by Product RM and Protection")
} else {
  df3t %>%
    kable() %>%
    kable_styling(
      bootstrap_options = c("striped", "hover", "condensed", "hold_position"),
      position = "center",
      stripe_color = "gray"
    ) %>%
    add_header_above(c("Above" = 4), bold = TRUE, background = "myblue3") %>%
    column_spec(2:3, width = "7em") %>%
    column_spec(1, width = "7em", border_left = TRUE) %>%
    column_spec(4, width = "7em", border_right = TRUE) %>%
    row_spec(0, bold = TRUE)
}
