Please see below head of dataframe "df.gad"

head(df.gad)
   Prod_RM_Group Product_Stage_H win_rate Bayer_products Competitor_products num_locations num_comparisons unique_comparisons yld_delta
1:             0              PR 37.27811             14                   8            48             338                 29        NA
2:             0              ND 45.41667              9                   7            42             240                 19        NA
3:             2              PR 54.43998             48                  16            92            6723                198        NA
4:             3              PR 54.76834             38                  10            81            5547                135        NA
5:             2              ND 68.02721             14                  15            89            2205                 68        NA
6:             3              ND 64.90455              9                  10            81            1362                 34        NA


when I call below function I got an error
"generate_breeding_locations_by_productRM_table(df.gad, title = "All Traits vs All Competitors' across Traits")"

Error in setnames(genadvPS, c("RM Group", "Locations", "Unique Comparisons", :
Can't assign 4 names to a 8 column data.table

Additonal details:

Prod_RM_Group ---->  RM Group
num_locations ---->  Locations
unique_comparisons ----> Unique Comparisons
num_comparisons -----> Individual Comparisons



generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  genadvPS <- dataframe
  genadvPS<- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS [,2:4][is.na(genadvPS [,2:4])] <- " "
  
  
  setnames(genadvPS,c("RM Group","Locations","Unique Comparisons","Individual Comparisons"))
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    kable(genadvPS,row.names = FALSE)%>% kable_styling(bootstrap_options=c("striped","hover","condensed","center",full_width = F, font_size = 0.5)) %>% 
      add_header_above(my_header, bold = T, background = "myblue3") %>% 
      column_spec(1,width = "5em",border_left = TRUE) %>% 
      column_spec(2,width = "4em") %>%
      column_spec(2:3,width = "8em") %>%
      column_spec(4,width = "8em",border_right = TRUE) %>%  row_spec(0,bold = T) 
  }
}

Please fix it
