if("Prod_RM_Group" %in% names(my_data)) {
  print(paste("Column type is:", class(my_data$Prod_RM_Group)))
} else {
  print("Column Prod_RM_Group does not exist in the data frame.")
}


my_data_sorted <- my_data[order(my_data$Prod_RM_Group, na.last = TRUE), ]


my_data$Prod_RM_Group <- as.numeric(as.character(my_data$Prod_RM_Group))
my_data_sorted <- my_data[order(my_data$Prod_RM_Group), ]




head(summary_tables_all_traits_three_years)
$region
          REGION_NAME yld_adv_sls win_rate_sls data_points comparisons_won num_of_locations check_yield comp_grp
1:     Central Plains         0.0         49.3       11357            5603              785        62.1        5
2:  Eastern Corn Belt         0.4         53.0        9588            5085              759        68.1        5
3:           Illinois         0.7         55.0       20235           11139              673        71.1        5
4:              MN/WI         0.3         51.8       20789           10766              937        66.0        5
5:            Midwest         0.2         51.7       35776           18499             1169        65.9        5
6:    Northern Plains         0.5         51.8       12941            6698              592        51.8        5
7: South & East Coast         0.2         50.5       10323            5208              681        67.8        5
8:              Total         0.3         52.1      121056           63023             5597        65.2        5

$RM
   Prod_RM_Group yld_adv_mat win_rate_mat data_points_mat comparisons_won_mat num_of_locations_mat check_yield_mat comp_grp_mat
1:             3   0.4000000     53.40000           29709               15858                 2094        68.60000            5
2:             4   0.3000000     51.70000           17489                9041                 1266        63.00000            5
3:             2   0.2000000     51.30000           46318               23784                 2906        67.80000            5
4:             5   1.1000000     57.00000             660                 376                  110        56.90000            5
5:             1   0.3000000     51.60000           19221                9909                 1583        62.20000            5
6:             0   0.5000000     53.10000            7461                3964                  474        49.50000            5
7:            00  -0.2000000     46.20000             186                  86                   44        43.50000            3
8:            7+  -1.2000000     41.70000              12                   5                    6        49.30000            1
9:         Total   0.3327698     52.06103          121056               63023                 5597        65.22925            5



