library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)

args <- commandArgs(trailingOnly = TRUE)


if (length(args) != 2) {
  stop("Please provide both country and year.")
}


country <- tolower(args[1])
year <- args[2]


dfS <- data.table(s3read_using(FUN = read.csv,
                               bucket = "bay-breeding-np-nadit-635590664227",
                               object = paste0("projects/nabd/commercial_report/NA_Soybean_P3_P4_ByField_H2H_Daily_", year, ".csv")))

# Preprocess data for USA
dfS.usa <- dfS[Product_Country_Flag == 'USA']
dfS.usa[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.usa[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+"))]
dfS.usa[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y2"))]

# Preprocess data for Canada
dfS.can <- dfS[Product_Country_Flag == 'CAN']
dfS.can[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.can[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("000", "00","0","1","2","3","4","5","6","7+"))]
dfS.can[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y"))]

# Create a new environment
env <- new.env()

# Assign data based on country to the environment
if (country == "usa") {
  country_name = "US"
  env$df <- dfS.usa
  env$dfS.usa <- dfS.usa
} else if (country == "can") {
  country_name = "Canada"
  env$df <- dfS.can
  env$dfS.can <- dfS.can
} else {
  stop("Invalid country specified.")
}

# Render the Rmd file using the specified environment
st <- format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_", year, "_Soy_Breeding_Performance_Report_", toupper(country), "_", st, ".pdf")
rmarkdown::render(paste0("dynamic_soy_breeding.Rmd"),
                  output_format = "pdf_document",
                  output_file = paste0('outputfiles_', year, '/breeding_', year, '/', outfile),
                  envir = env, params = list(country = country, country_name = country_name))
