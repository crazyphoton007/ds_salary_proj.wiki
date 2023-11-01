.df.sls[num_of_locations >= 5, comp_grp := cut(num_of_locations, breaks=c(5,11,26,51,100,999999999), include.lowest = T, labels = c(1,2,3,4,5))]
