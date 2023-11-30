df.gad
    Prod_RM_Group Product_Stage_H win_rate Bayer_products Competitor_products num_locations num_comparisons unique_comparisons yld_delta
 1:             0              PR 37.27811             14                   8            48             338                 29        NA
 2:             0              ND 45.41667              9                   7            42             240                 19        NA
 3:             2              PR 54.43998             48                  16            92            6723                198        NA
 4:             3              PR 54.76834             38                  10            81            5547                135        NA
 5:             2              ND 68.02721             14                  15            89            2205                 68        NA
 6:             3              ND 64.90455              9                  10            81            1362                 34        NA
 7:             4              ND 65.81722             12                   9            66            1138                 32        NA
 8:             4              PR 55.75132             45                   9            67            3973                117        NA
 9:             5              PR 60.28537             25                   3            49             841                 35        NA
10:             1              PR 51.11663             35                  10            67            2821                127        NA
11:             1              ND 45.68493             22                  10            67            1460                 74        NA
12:             6              PR 65.57377              6                   2            11              61                  6        NA
13:             6              ND 75.00000              2                   1            10              20                  2        NA
14:            7+              PR 79.24528              5                   2             9              53                  6        NA
15:            00              PR 43.24324              2                   2            18              37                  4        NA
16:       Overall              PR 54.35913            218                  62           257           20394                657 0.6299216
17:       Overall              ND 61.07393             68                  52           238            6425                229 1.7010440



```{r fig.align="center"}
generate_breeding_locations_by_productRM_table(df.gad, title = "All Traits vs All Competitors' across Traits")
```

generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {

  genadvPS <- dataframe[, .(Prod_RM_Group, num_locations, unique_comparisons, num_comparisons)]
  genadvPS <- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS[, 2:4][is.na(genadvPS[, 2:4])] <- " "

 
  setnames(genadvPS, old = c("Prod_RM_Group", "Product_Stage", "Bayer_products", "Competitor_products", "num_locations", "unique_comparisons", "num_comparisons"), 
           new = c("RM Group", "Product Stage", "Bayer Product", "Competitor Product", "Locations", "Unique Comparisons", "Individual Comparisons"))

  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    kable(genadvPS, row.names = FALSE) %>% 
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", 
                                         full_width = F, font_size = 0.5)) %>% 
      add_header_above(my_header, bold = T, background = "myblue3") %>% 
      column_spec(1, width = "5em", border_left = TRUE) %>% 
      column_spec(2, width = "4em") %>%
      column_spec(2:3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>%  
      row_spec(0, bold = T) 
  }
}