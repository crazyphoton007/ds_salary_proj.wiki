# Remove 'adv' column from df2t
df2t <- subset(df2t, select = -adv)

# Rename columns of df2t
colnames(df2t) <- c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons")

# Check if the dataframe is empty
if (nrow(df2t) == 0) {
    cat("No data available by Product RM and Protection")
} else {
    # Create a styled table using kable and additional features
    df2t %>%
      kable() %>%
      kable_styling(
        bootstrap_options = c("striped", "hover", "condensed", "hold_position"),
        position = "center",
        stripe_color = "gray"
      ) %>%
      add_header_above(
        c("Above&Below" = 4), 
        bold = TRUE, 
        background = "myblue3"
      ) %>%
      column_spec(2:3, width = "7em") %>%
      column_spec(1, width = "7em", border_left = TRUE) %>%
      column_spec(4, width = "7em", border_right = TRUE) %>%
      row_spec(0, bold = TRUE)
}
