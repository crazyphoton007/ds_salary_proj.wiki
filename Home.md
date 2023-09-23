include_comments <- grepl("with_comments", choice)
rmarkdown::render(outfile, output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
                  envir = env, params = list(include_comments = include_comments))
