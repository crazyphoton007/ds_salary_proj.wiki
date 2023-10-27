```{r results = 'hide'}
dftable <- s3read_using( FUN = read.csv,
                      bucket = "bay-breeding-np-nadit-635590664227",
                      object = "projects/nabd/commercial_report/comments_2020/soy_cm_report_comments.csv",
                      stringsAsFactors = FALSE)
dftable<-dftable[!apply(is.na(dftable[,2:8]) | dftable[,2:8] == "", 1, all),]
dftable <- dftable %>% filter(dftable$date == max(dftable$date))
dftable <- dftable %>% filter(dftable$timestamp == max(dftable$timestamp))
# write.csv(dftable,"soy_comments.csv",row.names = FALSE)
```

\tableofcontents


\pagebreak

```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")
```



\section{Brand Highlights}
#### All Bayer Brands: 
```{r comment = NA}
text <- cat(strwrap(str_split(dftable[1, 3], "\n")[[1]], 90),sep = "\n")
```

#### Asgrow:
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 4], "\n")[[1]], 90)),sep = "\n")
```

#### Channel:
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 5], "\n")[[1]], 90)),sep = "\n")
```

#### Regional Brands:
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 6], "\n")[[1]], 90)),sep = "\n")
```