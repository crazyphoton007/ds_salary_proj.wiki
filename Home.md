# Calculate Locations, Unique_Comparisons, and Individual_Comparisons for df2t
df2t <- df2[, .(Locations = length(unique(FIELD_NAME)), 
                Unique_Comparisons = length(unique(paste(Product_H, Product_C))),
                Individual_Comparisons = length(Yield_Diff)),
           by = .(Prod_RM_Group)]

# Rename columns
setnames(df2t, c("Prod_RM_Group", "Locations", "Unique_Comparisons", "Individual_Comparisons"))

if (nrow(df2t) == 0) {
  cat("No data available by Product RM and Protection")
} else {
  kable(df2t) %>%
    kable_styling(
      bootstrap_options = c("striped", "hover", "condensed", "hold_position"),
      position = "center",
      stripe_color = "gray"
    ) %>%
    add_header_above(c("Above&Below" = 4), bold = TRUE, background = "myblue3") %>%
    column_spec(2:3, width = "10em") %>%  # Adjust column width as needed
    column_spec(1, width = "10em", border_left = TRUE) %>%  # Adjust column width as needed
    column_spec(4, width = "10em", border_right = TRUE) %>%  # Adjust column width as needed
    row_spec(0, bold = TRUE)
}
