# Create df21 by processing Product_H
df21 <- df2 %>%
  select(Prod_RM_Group, Product_Stage_H, Product_H) %>%
  distinct() %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  summarise(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
  ungroup()

# Create df22 by processing Product_C
df22 <- df2 %>%
  select(Prod_RM_Group, Product_Stage_H, Product_C) %>%
  distinct() %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  summarise(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
  ungroup()

# Merge df21 and df22
df23 <- merge(df21, df22, by = c("Prod_RM_Group", "Product_Stage_H"))

# Order and rename columns
df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
rownames(df24) <- NULL
setnames(df24, c("Product RM Group", "Product Type", "Head", "Comparison"))

# Check for empty data
if (nrow(df24) == 0) {
  cat("No data available by Product RM")
} else {
  # Print the table with styling
  kable(df24, longtable = TRUE) %>%
    column_spec(2, width = "4em") %>%
    column_spec(1, width = "7em", border_left = TRUE) %>%
    column_spec(3, width = "7.5em") %>%
    column_spec(4, width = "7em", border_right = TRUE) %>%
    row_spec(0, bold = TRUE, color = 'blue') %>%
    kable_styling(
      bootstrap_options = c("striped", "hover", "condensed", "hold_position", "repeat_header"),
      position = "center",
      stripe_color = "gray"
    ) %>%
    kable_styling(latex_options = "repeat_header")
}
