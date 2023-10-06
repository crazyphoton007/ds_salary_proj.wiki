library(rmarkdown)
library(aws.s3)
library(data.table)

# Data preprocessing
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2023.csv"))

df <- df[(RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]

df[, HEAD_Trait := ifelse(CM_Trait_H %in% c('VT', "VT2", "TRE"), 'Above',
                         ifelse(CM_Trait_H %in% c('SS', "Qrome"), 'Above&Below',''))]
df[, Win_Lose := ifelse(Yield_Diff > 0, 1, 0)]
setnames(df, c("Loc_Field","HEAD_Trait"), c("loc","Trait_Package"))
df1 <- df[, HEAD_Trait := factor(Trait_Package, ordered = T, levels = c("Above", "Above&Below"))]
df1[, c('adv','win_rate', 'data_points') := 
       list(mean(Yield_Diff, na.rm = TRUE), 
            sum(Win_Lose)/length(Win_Lose)*100,
            length(Yield_Diff)),
     by = c('HEAD_Trait','Product_Stage_H')]

# Create a new environment and store the dataframes
env <- new.env()
env$df <- df
env$df1 <- df1

# Continue with rendering the Rmd
st = format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2022_Corn_Breeding_Performance_Report_",st, ".pdf")
rmarkdown::render("integrated-breeding-daily-file.Rmd", output_format = "pdf_document",
                  output_file = paste0('outputfiles_2023/breeding_2023/', outfile),
                  envir = env)
put_object(file=paste0('outputfiles_2023/breeding_2023/', outfile),
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/breeding_2022",
           object = outfile)
