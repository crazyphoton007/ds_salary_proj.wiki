
cat("#### 115 -\n\n")

# Extract the text
text_from_table <- dftable[1, 4]

# Remove any newlines within the comment, and also extra spaces
clean_text <- gsub("\\s+", " ", text_from_table)

# Print the cleaned text
cat(clean_text, "\n\n")


if (params$include_comments) {
  cat("\\textsf{#### 115 -}\n\n")
}

# Assuming you have loaded the required libraries and have the dftable data frame in place
text_from_table <- dftable[1, 3]

# Wrap the text to a width of 90 characters and print
cat(strwrap(text_from_table, 90), sep="\n")

