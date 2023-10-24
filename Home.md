library(data.table)
library(rmarkdown)

# Read the data from the S3 bucket
dfS <- data.table(s3read_using(FUN = read.csv,
                               bucket = "bay-breeding-np-nadit-635590664227",
                               object = "projects/nabd/commercial_report/NA_Soybean_P3_P4_ByField_H2H_Daily_2023.csv"))

# Preprocess the data for USA
dfS.usa <- dfS[Product_Country_Flag == 'USA']
dfS.usa[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.usa[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+"))]
dfS.usa[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y2"))]

# Preprocess the data for Canada
dfS.can <- dfS[Product_Country_Flag == 'CAN']
dfS.can[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.can[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("000", "00","0","1","2","3","4","5","6","7+"))]
dfS.can[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y"))]

# Create a new environment
env <- new.env()

# Assign data based on country to the environment
if (country == "usa") {
    env$df <- dfS.usa
} else if (country == "canada") {
    env$df <- dfS.can
} else {
    stop("Invalid country specified.")
}

# Render the Rmd file using the specified environment
st <- format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Soy_Breeding_Performance_Report_USA_", st, ".pdf")
rmarkdown::render("Soy_breeding_daily_report_USA_latest.Rmd",
                  output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = env)
