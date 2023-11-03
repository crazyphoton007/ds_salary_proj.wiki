# Assuming 'dataframe_yr01' is a data.table object

# Filtering rows where 'num_of_locations' is greater than 10
dataframe_yr01 <- dataframe_yr01[num_of_locations > 10]

# Applying the cut function to create 'comp_grp' based on 'num_of_locations'
dataframe_yr01[, comp_grp := cut(num_of_locations, 
                                 breaks = c(11, 26, 51, 100, 999999999), 
                                 include.lowest = TRUE, 
                                 labels = c(1, 2, 3, 4))]
