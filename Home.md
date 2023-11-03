# Load the necessary libraries
library(data.table)
library(aws.s3)

# Read the data from S3
dftable <- s3read_using(FUN = fread,  # using fread from data.table instead of read.csv
                        bucket = "bay-breeding-np-nadit-635590664227",
                        object = "projects/nabd/commercial_report/comments_2020/corn_cm_report_comments.csv",
                        stringsAsFactors = FALSE)

# Convert the data to a data.table if it's not already
setDT(dftable)

# Removing rows where all columns from 2 to 14 are NA or ""
dftable <- dftable[!apply(is.na(dftable[, 2:14, with = FALSE]) | dftable[, 2:14, with = FALSE] == "", 1, all)]

# Filtering for the max date
dftable <- dftable[date == max(date), ]

# Filtering for the max timestamp
dftable <- dftable[timestamp == max(timestamp), ]
