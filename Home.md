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

generate_filenames_for_year <- function(current_year, date_to_week_mapping) {
  
  base_folder <- "projects/nabd/commercial_report/corn/"
  
  filenames <- list()
  
  # Loop from the current year to five years before
  for (i in 0:5) {
    year <- as.integer(current_year) - i
    folder_name <- paste(base_folder, "corn_H2H_", year, "_weeklydata/", sep="")
    filenames[[i + 1]] <- generate_current_week_filename(folder = folder_name,
                                                         date_to_week_mapping = date_to_week_mapping)
  }
  
  return(filenames)
}

# current_year <- format(Sys.time(), "%Y")
current_year <- "2023"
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
# ... [rest of your processing and logic code]

df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

st = format(Sys.time(), "%b_%d_%Y")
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

include_comments <- grepl("with_comments", choice)
rmarkdown::render(outfile, output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
                  envir = env, params = list(include_comments = include_comments))
