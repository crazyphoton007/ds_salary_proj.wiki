.df.sls <- .df.sls[num_of_locations >= 5]
.df.sls[, comp_grp := as.character(cut(num_of_locations, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5)))]
