```{r comments-section3, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 115 -\n")
}
text_from_table <- str_split(dftable[1, 4], "\n")[[1]]
clean_text <- gsub("\\s+", " ", paste(text_from_table, collapse=" "))
cat(clean_text, "\n")
```
