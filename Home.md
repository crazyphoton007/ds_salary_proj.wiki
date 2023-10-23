generate_breeding_product_lists_by_productRM_table <- function(dataframe, country = "USA") {
  
  dfS.gad1 <- dataframe
  df21 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
  
  df21 <- df21 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
    select(-Product_H) %>%
    distinct() %>%
    ungroup()
  
  df22 <- unique(dfS.gad1[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
  
  df22 <- df22 %>%
    group_by(Prod_RM_Group, Product_Stage_H) %>%
    mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
    select(-Product_C) %>%
    distinct() %>%
    ungroup()
  
  df23 <- merge(df21, df22, by=c("Prod_RM_Group", "Product_Stage_H"))
  df24 <- df23[order(df23$Prod_RM_Group, df23$Product_Stage_H),]
  rownames(df24) <- NULL
  
  if (country == "USA") {
    setnames(df24, c("Product RM Group", "Product Type", "Head", "Comparison"))
    col1_width <- "7em"
    col2_width <- "4em"
    col3_width <- "7.5em"
    col4_width <- "7em"
  } else {  # Canada
    setnames(df24, c("RM Group", "Product Type", "Head", "Comparison"))
    col1_width <- "4em"
    col2_width <- "4em"
    col3_width <- "8em"
    col4_width <- "8em"
  }
  
  if (nrow(df24) == 0) {
    cat("No data available by product RM and product type")
  } else {
    kable(df24, longtable = TRUE) %>%
      column_spec(2, width = col2_width) %>% 
      column_spec(1, width = col1_width, border_left = TRUE) %>%
      column_spec(3, width = col3_width) %>%
      column_spec(4, width = col4_width, border_right = TRUE) %>% 
      row_spec(0, bold = T, color = 'blue') %>% 
      kable_styling(
        bootstrap_options=c("striped", "hover", "condensed", "hold_position", "repeat_header"),
        position = "center",
        stripe_color = "gray"
      ) %>%
      kable_styling(latex_options = "repeat_header")
  }
}
