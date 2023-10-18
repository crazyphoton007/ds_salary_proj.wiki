df3t <- subset(df3t, select = -adv)

setnames(df3t, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))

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


 
```
 
\pagebreak
 
\Large __Products in Above&Below Ground__
 
```{r}
df2 <- subset(df,(df$Trait_Package == "Above&Below"))
 
df2[, Prod_RM_Group:= factor(Prod_RM_Group, ordered = T, levels = c("70", "75", "80", "85", "90","95", "100", "105", "110", "115", "120"))]
df2<- df2[order(df2$Prod_RM_Group),]
```
 
 
```{r echo=FALSE, results='asis'}
    options(knitr.kable.NA = '')

df21 <- df2 %>%
  select(Prod_RM_Group, Product_Stage_H, Product_H) %>%
  distinct() %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  summarise(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
  ungroup()


df22 <- df2 %>%
  select(Prod_RM_Group, Product_Stage_H, Product_C) %>%
  distinct() %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  summarise(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
  ungroup()


df23 <- merge(df21, df22, by = c("Prod_RM_Group", "Product_Stage_H"))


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