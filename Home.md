library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)

Sys.setenv(TZ = "America/Chicago")

# Load date-to-week mapping
date_to_week_mapping <- s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)


generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  
  # this_week <- date_to_week_mapping %>% 
  #   filter(
  #     date == format(Sys.time(), "%Y-%m-%d"))
  
  # Set this_week for testing
  this_week <- "week00"
  
  list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
  
  keys <- list_objects$Key
  
  keys_no_extension <- tools::file_path_sans_ext(keys)
  
  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]
  
  if (is.null(key) || length(key) == 0) {
    stop("No file found for the specified week.")
  } else if (length(key) > 1) {
    stop("multiple week data available")
  }
  
  return(key)
}


filenames_list <- generate_filenames_for_year(current_year, date_to_week_mapping)

file_name <- filenames_list[[1]]
file_name_previous <- filenames_list[[2]]
file_name_previous_previous <- filenames_list[[3]]
file_name_previous_4years <- filenames_list[[4]]
file_name_previous_5years <- filenames_list[[5]]

# Load data from S3 bucket
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = file_name,
                              stringsAsFactors = F))

# Prompt user for input
choice <- readline(prompt = "Please enter the type of report (options:
                   commercial-report_1_3_with_comments,
                   commercial-report_1_3_without_comments,
                   commercial-report_2_2_with_comments, commercial-report_2_2_without_comments): ")

# Based on user choice, process data and adjust output Rmd filename
if (choice == "commercial-report_1_3_with_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_1_3_without_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_2_2_with_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_2_2_without_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else {
  stop("Invalid choice. Please enter a valid report type.")
}

df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

# Assuming the function generate_summary_tables_moisture() is available in the environment
# df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")

st = format(Sys.time(), "%b_%d_%Y")
# outfile_pdf = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_", str_sub(outfile, start = 1, end = -5), "_", st, "_", this_week, ".pdf")
# outfile_pdf = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_", choice, "_", st, "_", this_week, ".pdf")

# current_year <- format(Sys.time(), "%Y")
current_year <- "2023"

outfile_pdf = paste0("NA_", current_year, "_Corn_Commercial_Product_Performance_Report_", choice, "_", st, "_", this_week, ".pdf")


# Prepare the environment for rendering the Rmd
env <- new.env()
env$df <- df
env$df.d.p <- df.d.p
env$file_name_previous <- file_name_previous
env$file_name_previous_previous <- file_name_previous_previous
env$file_name_previous_previous <- file_name_previous_previous
env$file_name_previous_4years <- file_name_previous_4years
env$file_name_previous_5years <- file_name_previous_5years



# Render Rmd
# rmarkdown::render(outfile, output_format = "pdf_document",
#                   output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
#                   envir = env)

include_comments <- grepl("with_comments", choice)
rmarkdown::render(outfile, output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
                  envir = env, params = list(include_comments = include_comments))

