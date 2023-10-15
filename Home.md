# Load the data
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = "projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_2023.csv"))

# Dynamic Filtering Based on Report Setting
filter_condition <- params$report_setting == "+2/-2" | params$report_setting == "+1/-3"
df <- df[filter_condition, |(RM_Diff_2_Flag == TRUE | RM_Diff_2_Flag == 'TRUE' | 
                             RM_Diff_1_3_Flag == TRUE | RM_Diff_1_3_Flag == 'TRUE')]

# Create HEAD_Trait column
df[, HEAD_Trait := ifelse(CM_Trait_H %in% c('VT', "VT2", "TRE"), 'Above',
                           ifelse(CM_Trait_H %in% c('SS', "Qrome"), 'Above&Below',''))]

# Create Win_Lose column
df[, Win_Lose := ifelse(Yield_Diff > 0, 1, 0)]

# Rename columns
setnames(df, c("Loc_Field","HEAD_Trait"), c("loc","Trait_Package"))

# Create df1 with factorized HEAD_Trait
df1 <- copy(df)
df1[, HEAD_Trait := factor(Trait_Package, ordered = TRUE, levels = c("Above", "Above&Below"))]

# Calculate adv, win_rate, and data_points by HEAD_Trait and Product_Stage_H
df1[, c('adv','win_rate', 'data_points') := 
       list(mean(Yield_Diff, na.rm = TRUE), 
            sum(Win_Lose) / .N * 100,
            .N),
     by = c('HEAD_Trait', 'Product_Stage_H')]

# Create unique df1
df1 <- unique(df1[, list(Trait_Package, Product_Stage_H, adv, win_rate, data_points)])
