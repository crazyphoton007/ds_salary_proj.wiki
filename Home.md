df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
rownames(df24) <- NULL
setnames(df24, c("Product RM Group", "Product Type", "Head", "Comparison"))


if (nrow(df24) == 0) {
  cat("No data available by Product RM")
} else {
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

 
```
 
 
\pagebreak
 
\Large __Products in Above Ground Graphs__
 
```{r echo=FALSE, results='asis'}
    options(knitr.kable.NA = '')

combine_product_column <- function(data, column_name) {
  data %>%
    select(Prod_RM_Group, Product_Stage_H, all_of(column_name)) %>%
    distinct() %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    summarise(new_column = paste(!!sym(column_name), collapse = "\n"))
}

df31 <- combine_product_column(df3, "Product_H") %>% 
  rename(Product_H_combined = new_column)

df32 <- combine_product_column(df3, "Product_C") %>% 
  rename(Product_C_combined = new_column)

df33 <- merge(df31, df32, by = c("Prod_RM_Group", "Product_Stage_H"))
df34 <- df33[order(df33$Prod_RM_Group, df33$Product_Stage_H), ]
rownames(df34) <- NULL
setnames(df34, c("Product RM Group", "Product Type", "Head", "Comparison"))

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
