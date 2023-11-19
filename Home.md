library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)

args <- commandArgs(trailingOnly = TRUE)

if (length(args) != 2) {
  stop("Please provide both country and year.")
}

data_input <- tolower(args[1])
year <- args[2]

# Conditionally read the data based on the input
if (data_input == "blue") {
  # Code to read and process "blue" data
  df <- data.table(s3read_using(FUN = read.csv,
                                stringsAsFactors = FALSE,
                                bucket = "bay-breeding-np-nadit-635590664227",
                                object = "projects/nabd/commercial_report/NA_reports_2023/NA_Corn_P1_P4_Performance_Summary/Corn_H2H_2023_data/test_short.csv"))
  
} else if (data_input == "blup") {
  # Code to read and process "blup" data
  df <- fread("/mnt/NA_Short_Corn_P1_P4_Performance_Summary_BLUP_YLD_Only_2023.csv")
} else {
  stop("Invalid data type. Please specify 'blue' or 'blup'.")
}

# Common processing steps for both data types
df_yield <- df[TRIAL_TYPE == 'Short' & TRAIT_CODE == 'GYLD_BE' & RM_DIFF_LESS_2_FLAG == 'TRUE' & CM_Trait_Matched_Flag == 'TRUE' & CHECK_TYPE == "True_Check"]
df_yield[, MARKET := factor(MARKET, levels = c("RM115", "RM110", "RM105", "RM100"))]
df_yield[, product_segment := ifelse(COUNTRY == "Canada", "Canada", product_segment)]
df_yield[, ADV_STATUS := gsub("-*", "", ADV_STATUS)]
df_yield[, RM_DIFF_LESS_2_FLAG := as.character(RM_DIFF_LESS_2_FLAG)]
df_yield[, CM_Trait_Matched_Flag := as.character(CM_Trait_Matched_Flag)]

# Create a new environment
env <- new.env()
env$df <- df
env$df_yield <- df_yield

# Dynamically construct the output file path
output_dir <- paste0('outputfiles_', year, '/', data_input, '_', year, '/')
outfile = paste0("Corn_", year, "p1_p4_performance_summary_pipeline_", data_input, ".pdf")

# Create the directory if it doesn't exist
dir.create(output_dir, recursive = TRUE, showWarnings = FALSE)

# Render the RMarkdown document
rmarkdown::render(paste0("dynamic_short.Rmd"),
                  output_format = "pdf_document",
                  output_file = paste0(output_dir, outfile),
                  envir = env)
