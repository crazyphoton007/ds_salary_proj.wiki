.df.mat <- .df.mat[num_of_locations_mat >= 5]
.df.mat[, comp_grp_mat := as.character(cut(num_of_locations_mat, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5)))]
