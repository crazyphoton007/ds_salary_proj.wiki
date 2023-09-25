header-includes:
   - "\\renewcommand{\\sfdefault}{phv}"  # phv is Helvetica, which is Arial-like
   - "\\renewcommand{\\familydefault}{\\sfdefault}"

text <- cat("\\textsf{", strwrap(str_split(dftable[1, 4], "\n")[[1]], 90), "}", sep = "\n")
