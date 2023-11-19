library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)




args <- commandArgs(trailingOnly = TRUE)


if (length(args) != 2) {
  stop("Please provide both country and year.")
}




data <- tolower(args[1])
year <- args[2]

data = "blue"
year = 2023

df <- data.table(s3read_using(FUN = read.csv,
                              stringsAsFactors = FALSE,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = "projects/nabd/commercial_report/NA_reports_2023/NA_Corn_P1_P4_Performance_Summary/Corn_H2H_2023_data/test_short.csv"))


df_yield <- df[TRIAL_TYPE == 'Short' & TRAIT_CODE == 'GYLD_BE' & RM_DIFF_LESS_2_FLAG == 'TRUE' & CM_Trait_Matched_Flag == 'TRUE' & CHECK_TYPE == "True_Check"]
df_yield[, MARKET := factor(MARKET, levels = c("RM115", "RM110", "RM105", "RM100"))]
df_yield[, product_segment := ifelse(COUNTRY == "Canada", "Canada", product_segment)]
df_yield[, ADV_STATUS := gsub("-*", "", ADV_STATUS)]
df_yield[, RM_DIFF_LESS_2_FLAG := as.character(RM_DIFF_LESS_2_FLAG)]
df_yield[, CM_Trait_Matched_Flag := as.character(CM_Trait_Matched_Flag)]




df <- fread("/mnt/NA_Short_Corn_P1_P4_Performance_Summary_BLUP_YLD_Only_2023.csv")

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
  
   
   
outfile = paste0("Corn_", year, "p1_p4_performance_summary_pipeline", data, "_", ".pdf")
rmarkdown::render(paste0("dynamic_short.Rmd"),
                  output_format = "pdf_document",
                  output_file = paste0('outputfiles_', year, '/blup_', year, '/', outfile),
                  envir =env) 

