if (params$include_comments) {
  cat("#### Genetic Advantage: -\n")
}
# Replace curly braces and print
text_to_print <- gsub("\\{", "\\\\{", str_split(dftable[1, 12], "\n")[[1]])
text_to_print <- gsub("\\}", "\\\\}", text_to_print)
cat("\\begin{verbatim}\n")
cat(strwrap(text_to_print, 90), sep = "\n")
cat("\\end{verbatim}\n")
