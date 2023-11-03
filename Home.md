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

generate_table_repeat_header(df24)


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

generate_table_repeat_header(df34)

```