In this below code also we have same problem there is a slight change in the both function "generate_breeding_product_lists_by_productRM_table"

Below canada rmd file chunck

generate_breeding_product_lists_by_productRM_table <- function(dataframe) {
  dfS.gad1 <- dataframe
  df21 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
 
  df21 <- df21 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
    select(-Product_H ) %>%
    distinct() %>%
    ungroup()
  
  df22 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
  
  df22 <- df22 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
    select(-Product_C ) %>%
    distinct() %>%
    ungroup()
  
  df23 <- merge(df21,df22,by=c("Prod_RM_Group","Product_Stage_H"))
  df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
  rownames(df24) <- NULL
  setnames(df24,c("RM Group","Product Type","Head","Comparison"))
  if (nrow(df24) == 0) {
    cat("No data available by product RM and product type")
  } else {
    kable(df24,longtable = TRUE)%>%
        column_spec(2,width = "4em") %>%   column_spec(1,width = "4em",border_left = TRUE) %>%
        column_spec(3,width = "8em") %>%
        column_spec(4,width = "8em",border_right = TRUE) %>%  row_spec(0,bold = T,color = 'blue') %>%  kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position","repeat_header"),position = "center",stripe_color = "gray")  %>% kable_styling(latex_options = "repeat_header")
  }
}

```{r echo=False, results = 'axis'}
options(knitr.kable.NA = '')
dfS.gad2 <- dfS[BRAND_C == 'PIONEER' & CM_Trait_H == 'XF' & CM_Trait_C == "ENLIST E3"]
generate_breeding_product_lists_by_productRM_table(dfS.gad2)
```

Below usa rmd file chunck

generate_breeding_product_lists_by_productRM_table <- function(dataframe) {
  dfS.gad1 <- dataframe
  df21 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
 
  df21 <- df21 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
    select(-Product_H ) %>%
    distinct() %>%
    ungroup()
  
  df22 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
  
  df22 <- df22 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
    select(-Product_C ) %>%
    distinct() %>%
    ungroup()
  
  df23 <- merge(df21,df22,by=c("Prod_RM_Group","Product_Stage_H"))
  df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
  rownames(df24) <- NULL
  setnames(df24,c("Product RM Group","Product Type","Head","Comparison"))
  if (nrow(df24) == 0) {
    cat("No data available by product RM and product type")
  } else {
    kable(df24,longtable = TRUE)%>%
        column_spec(2,width = "4em") %>%   column_spec(1,width = "7em",border_left = TRUE) %>%
        column_spec(3,width = "7.5em") %>%
        column_spec(4,width = "7em",border_right = TRUE) %>%  row_spec(0,bold = T,color = 'blue') %>%  kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position","repeat_header"),position = "center",stripe_color = "gray")  %>% kable_styling(latex_options = "repeat_header")
  }
}


```{r echo=False, results = 'axis'}
options(knitr.kable.NA = '')
dfS.gad1 <- dfS.can
dfS.gad1 <- dfS.gad1 %>% 
  filter(CM_Trait_Matched_Flag == T)
generate_breeding_product_lists_by_productRM_table(dfS.gad1)
```