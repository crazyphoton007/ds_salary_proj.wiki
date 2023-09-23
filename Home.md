> rmarkdown::render(outfile, output_format = "pdf_document",
+                   output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
+                   envir = env)


processing file: integrated_file.Rmd
Error in parse_block(g[-1], g[1], params.src, markdown_mode) : 
  Duplicate chunk label 'comments-section', which has been used for the chunk:
text <- cat((strwrap(str_split(dftable[1, 2], "\n")[[1]], 90)),sep = "\n")