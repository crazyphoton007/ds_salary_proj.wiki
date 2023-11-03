dataframe_yr01 <- dataframe_yr01[num_of_locations > 10, comp_grp := cut(num_of_locations, breaks=c(11, 26, 51, 100, 999999999), include.lowest = TRUE, labels = c(1, 2, 3, 4))]
