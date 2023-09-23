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

# Set this_week for testing
this_week <- "week00"

generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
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

file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)

# Load data from S3 bucket
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = file_name,
                              stringsAsFactors = F))



# Filter data
df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

# Assuming the function generate_summary_tables_moisture() is available in the environment
# df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")

st = format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_", st, "_", this_week, ".pdf")

# Prepare the environment for rendering the Rmd
env <- new.env()
env$df <- df
env$df.d.p <- df.d.p


# Render Rmd
rmarkdown::render("commercial-report.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = env)
