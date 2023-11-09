# raw data
df <- data.table(s3read_using(FUN = read.csv,
                              stringsAsFactors = FALSE,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object =   "projects/nabd/commercial_report/NA_reports_2023/NA_Corn_P1_P4_Performance_Summary/Corn_H2H_2023_data/NA_Tall_Corn_P1_P4_Performance_Summary_YLD_MST_2023.csv"))