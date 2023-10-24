dfS<- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = "projects/nabd/commercial_report/NA_Soybean_P3_P4_ByField_H2H_Daily_2023.csv"))


dfS.usa <- dfS[Product_Country_Flag == 'USA']
dfS.usa[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.usa[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+"))]
dfS.usa[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y2"))]



dfS.can <- dfS[Product_Country_Flag == 'CAN']
dfS.can[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.can[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("000", "00","0","1","2","3","4","5","6","7+"))]
dfS.can[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y"))]

env <- new.env()

if country is usa 

env$df <- df.usa

if country is canada

env$df1 <- df.can


st=format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Soy_Breeding_Performance_Report_USA_",st,".pdf")
rmarkdown::render("Soy_breeding_daily_report_USA_latest.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),envir = env)