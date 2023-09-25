```{r comments-section10, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 80 -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 11], "\n")[[1]], 90), "}", sep = "\n")
```
 
 
 
```{r comments-section11, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### Genetic Advantage: -\n")
}
text <- cat("\\texttt{", strwrap(str_split(dftable[1, 12], "\n")[[1]], 90), "}", sep = "\n")
