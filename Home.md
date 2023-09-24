```{r comments-section3, eval=params$include_comments, results='asis'}
if (params$include_comments) {
  cat("#### 115 -\n")
}

# Get the text and clean it
clean_text <- dftable[1, 4]
clean_text <- gsub("\n", " ", clean_text)         # Replace newline with space
clean_text <- gsub("\\s+", " ", clean_text)       # Replace multiple spaces with a single space

# Print the cleaned text
cat(clean_text, "\n")
