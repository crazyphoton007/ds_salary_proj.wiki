df31 <- unique(df3[, list(Prod_RM_Group, Product_Stage_H, Product_H)])
df31 <- df31 %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  mutate(Product_H_combined = paste(Product_H, collapse = "\n")) %>%
  select(-Product_H ) %>%
  distinct() %>%
  ungroup()
 
df32 <- unique(df3[, list(Prod_RM_Group, Product_Stage_H, Product_C)])
df32 <- df32 %>%
  group_by(Prod_RM_Group, Product_Stage_H) %>%
  mutate(Product_C_combined = paste(Product_C, collapse = "\n")) %>%
  select(-Product_C ) %>%
  distinct() %>%
  ungroup()
 
df33 <- merge(df31,df32,by=c("Prod_RM_Group","Product_Stage_H"))
df34 <- df33[order(df33$Prod_RM_Group, df33$Product_Stage_H),]
rownames(df34) <- NULL
setnames(df34,c("Product RM Group","Product Type","Head","Comparison"))
if (nrow(df34) == 0) {
  cat("No data available by Product RM")
} else {
  kable(df34,longtable = TRUE)%>% 
         column_spec(2,width = "4em") %>%   column_spec(1,width = "7em",border_left = TRUE) %>% 
        column_spec(3,width = "7.5em") %>%
         column_spec(4,width = "7em",border_right = TRUE) %>%  row_spec(0,bold = T,color = 'blue') %>%  kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position"),position = "center",stripe_color = "gray") %>% kable_styling(latex_options = "repeat_header")
}