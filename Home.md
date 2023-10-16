# Create df31 by processing Product_H
df31 <- df3 %>%
  select(Prod_RM_Group, Product_Stage_H, Product_H) %>%
  distinct() %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  summarise(Product_H_combined = paste(Product_H, collapse = "\n"))

# Create df32 by processing Product_C
df32 <- df3 %>%
  select(Prod_RM_Group, Product_Stage_H, Product_C) %>%
  distinct() %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  summarise(Product_C_combined = paste(Product_C, collapse = "\n"))

# Merge df31 and df32
df33 <- merge(df31, df32, by = c("Prod_RM_Group", "Product_Stage_H"))

# Order and rename columns
df34 <- df33[order(df33$Prod_RM_Group, df33$Product_Stage_H), ]
rownames(df34) <- NULL
setnames(df34, c("Product RM Group", "Product Type", "Head", "Comparison"))

# Check if there is data
if (nrow(df34) == 0) {
  cat("No data available by Product RM")
} else {
  kable(df34, longtable = TRUE) %>%
    column_spec(2, width = "4em") %>%
    column_spec(1, width = "7em", border_left = TRUE) %>%
    column_spec(3, width = "7.5em") %>%
    column_spec(4, width = "7em", border_right = TRUE) %>%
    row_spec(0, bold = TRUE, color = 'blue') %>%
    kable_styling(
      bootstrap_options = c("striped", "hover", "condensed", "hold_position"),
      position = "center",
      stripe_color = "gray"
    ) %>%
    kable_styling(latex_options = "repeat_header")
}
