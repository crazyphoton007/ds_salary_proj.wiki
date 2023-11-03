# Removing rows where all columns from 2 to 14 are NA or ""
dftable <- dftable[!apply(is.na(dftable[, 2:14, with = FALSE]) | dftable[, 2:14, with = FALSE] == "", 1, all)]

# Filtering for the max date
dftable <- dftable[date == max(date), ]

# Filtering for the max timestamp
dftable <- dftable[timestamp == max(timestamp), ]