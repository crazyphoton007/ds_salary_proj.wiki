
```{r performance-comment-header, echo=FALSE, results='asis'}
if (params$include_comments) {
  cat("\\section{Performance Comments:}\n")
  cat("\\small\n\n")
}
```



```{r comments-section3, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 115 -\n")
}
text <- cat((strwrap(str_split(dftable[1, 4], "\n")[[1]], 90)),sep = "\n")
```

