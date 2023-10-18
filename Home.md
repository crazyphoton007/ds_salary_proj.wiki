df2t <- subset(df2t, select = -adv)

colnames(df2t) <- c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons")


if (nrow(df2t) == 0) {
    cat("No data available by Product RM and Protection")
} else {
    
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



```
 
 
\pagebreak
 
\Large __Corn Above Ground Product Performance vs Pioneer by Product RM Group__
 
\vspace{1em}
```{r}

df3 <- subset(df, Trait_Package == "Above")


df3[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, levels = c("70", "75", "80", "85", "90", "95", "100", "105", "110", "115", "120"))]


df3 <- df3[order(Prod_RM_Group)]

df3p <- summarize_data(df3, c("Prod_RM_Group", "Product_Stage_H"))

df3p <- unique(df3p)


df3t <- summarize_data(df3, "Prod_RM_Group")

df3t <- unique(df3t)

```
 
```{r fig.height=5,fig.width=5,fig.align="center"}
gnad_a_plot <- breeding_rm_ps_plot(df3p) + ggtitle("Above Ground YLD Advantage \n by Product RM Group")
print(gnad_a_plot)
```
 
 
```{r}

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


 