
```{r comments-section3, eval=params$include_comments, results='asis'}

if (params$include_comments) {
  cat("#### 115 -\n")
}
text <- cat((strwrap(str_split(dftable[1, 4], "\n")[[1]], 90)),sep = "\n")

```