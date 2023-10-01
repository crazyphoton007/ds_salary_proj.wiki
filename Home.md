df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2023.csv"))

# Dynamic Filtering Based on Report Setting
if(params$report_setting == "+2/-2") {
    df <- df[(RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
} else if(params$report_setting == "+1/-3") {
    df <- df[(RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
}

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
df1 <- unique(df1[, list(Trait_Package, Product_Stage_H, adv,win_rate, data_points)])
