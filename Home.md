```{r comments-section3, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 115 -\n\n")
}

# Extract the text
text_from_table <- dftable[1, 4]

# Remove any newlines within the comment, and also extra spaces
clean_text <- gsub("\\s+", " ", text_from_table)

# Print the cleaned text
cat(clean_text, "\n\n")

#### 115 -
```{r comment = NA}
text <- cat((strwrap(str_split(dftable[1, 4], "\n")[[1]], 90)),sep = "\n")
```