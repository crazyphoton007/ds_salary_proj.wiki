.df.age <- .df.age[num_of_locations_age >= 5]
.df.age[, comp_grp := as.character(cut(num_of_locations_age, breaks=c(5,11,26,51,100,999999999), include.lowest = TRUE, labels = c(1,2,3,4,5)))]
