dftable <- s3read_using( FUN = read.csv,
                         bucket = "bay-breeding-np-nadit-635590664227",
                         object = "projects/nabd/commercial_report/comments_2020/corn_cm_report_comments.csv",
                         stringsAsFactors = FALSE
)
 
dftable<-dftable[!apply(is.na(dftable[,2:14]) | dftable[,2:14] == "", 1, all),]
dftable <- dftable %>% filter(dftable$date == max(dftable$date))
dftable <- dftable %>% filter(dftable$timestamp == max(dftable$timestamp)