```{r}
df2 <- subset(df, Trait_Package == "Above&Below")

df2[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = c("70", "75", "80", "85", "90", "95", "100", "105", "110", "115", "120"))]
df2 <- df2[order(df2$Prod_RM_Group),]



df2p <- summarize_data(df2, c("Prod_RM_Group", "Product_Stage_H"))
df2p <- unique(df2p[, .(Prod_RM_Group, Product_Stage_H, adv, num_locations, unique_comparisons, ind_comparisons)])

df2t <- summarize_data(df2, "Prod_RM_Group")
df2t <- unique(df2t[, .(Prod_RM_Group, adv, num_locations, unique_comparisons, ind_comparisons)])

 
```
 
```{r fig.height=5,fig.width=5,fig.align="center"}
gnad_ab_plot <- breeding_rm_ps_plot(df2p) + ggtitle("Above&Below Ground YLD Advantage \n by Product RM Group")
print(gnad_ab_plot)
```
 
 
```{r}

df2t <- subset(df2t, select = -adv)

colnames(df2t) <- c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons")

generate_table(df2t, "Above&Below")

```
 
 
\pagebreak
 
\Large __Corn Above Ground Product Performance vs Pioneer by Product RM Group__
 
\vspace{1em}
```{r}


df3 <- subset(df, Trait_Package == "Above")


df3[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = c("70", "75", "80", "85", "90", "95", "100", "105", "110", "115", "120"))]
df3 <- df3[order(df3$Prod_RM_Group),]
# df3 <- df3[order(Prod_RM_Group)]

df3p <- summarize_data(df3, c("Prod_RM_Group", "Product_Stage_H"))

# df3p <- unique(df3p)
df3p <- unique(df3p[, .(Prod_RM_Group, Product_Stage_H, adv, num_locations, unique_comparisons, ind_comparisons)])


df3t <- summarize_data(df3, "Prod_RM_Group")
df3t <- unique(df3t)


df3t <- summarize_data(df3, "Prod_RM_Group")
df3t <- unique(df3t[, .(Prod_RM_Group, adv, num_locations, unique_comparisons, ind_comparisons)])
```
 
```{r fig.height=5,fig.width=5,fig.align="center"}
gnad_a_plot <- breeding_rm_ps_plot(df3p) + ggtitle("Above Ground YLD Advantage \n by Product RM Group")
print(gnad_a_plot)
```
 
 
```{r}

df3t <- subset(df3t, select = -adv)

setnames(df3t, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))

generate_table(df3t, "Above")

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