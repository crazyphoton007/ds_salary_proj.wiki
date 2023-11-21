if("Prod_RM_Group" %in% names(my_data)) {
  print(paste("Column type is:", class(my_data$Prod_RM_Group)))
} else {
  print("Column Prod_RM_Group does not exist in the data frame.")
}


my_data_sorted <- my_data[order(my_data$Prod_RM_Group, na.last = TRUE), ]


my_data$Prod_RM_Group <- as.numeric(as.character(my_data$Prod_RM_Group))
my_data_sorted <- my_data[order(my_data$Prod_RM_Group), ]
