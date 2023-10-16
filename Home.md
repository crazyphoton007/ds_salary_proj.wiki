df2t<- subset(df2t,select = -adv)
setnames(df2t,c("Product RM Group","Locations","Unique Comparisons","Individual Comparisons"))
if (nrow(df2t) == 0) {
  cat("No data available by Product RM and Protection")
} else {
  kable(df2t)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","hold_position"),position = "center",stripe_color = "gray") %>%
  add_header_above(c("Above&Below" = 4), bold = T, background = "myblue3") %>%
         column_spec(2:3,width = "7em") %>%   column_spec(1,width = "7em",border_left = TRUE) %>%
         column_spec(4,width = "7em",border_right = TRUE) %>%  row_spec(0,bold = T)
}