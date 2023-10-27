```{r comment = NA}
# note: 2022 comments will be added in the 2020 file
dftable <- s3read_using( FUN = read.csv,
                         bucket = "bay-breeding-np-nadit-635590664227",
                         object = "projects/nabd/commercial_report/comments_2020/corn_cm_report_comments.csv",
                         stringsAsFactors = FALSE
)
 
dftable<-dftable[!apply(is.na(dftable[,2:14]) | dftable[,2:14] == "", 1, all),]
dftable <- dftable %>% filter(dftable$date == max(dftable$date))
dftable <- dftable %>% filter(dftable$timestamp == max(dftable$timestamp))
# write.csv(dftable,"corn_comments.csv",row.names = FALSE)
```

```{r comments-section1, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")
```


```{r performance-comment-header, echo=FALSE, results='asis'}
if (params$include_comments) {
  cat("\\section{Performance Comments:}\n")
  cat("\\small\n\n")
}
``` 

```{r comments-section2, eval=params$include_comments}
text <- cat((strwrap(str_split(dftable[1, 3], "\n")[[1]], 90)),sep = "\n")
```


```{r comments-section3, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### 115 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 4], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```


```{r comments-section4, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 110 -\n")
}

text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 5], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
```


```{r comments-section5, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 105 -\n")
}