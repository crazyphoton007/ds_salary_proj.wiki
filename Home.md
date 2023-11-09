> df1 <- fread("/mnt/NA_Tall_Corn_P1_P4_Performance_Summary_BLUP_2023.csv")
> column_names <- names(df1)
> print(column_names)
 [1] "MARKET"                     "PEDIGREE_NAME_H"            "trial_type"                 "stage"                      "trait"                      "report_name"                "PEDIGREE_NAME_NON_RIB_H"    "PEDIGREE_BASE_H"           
 [9] "PRE_CM_NAME_H"              "BRAND_H"                    "PRODUCT_NAME_ALIAS_H"       "CM_RM_H"                    "PROTECTION_H"               "CROP_TYPE_H"                "BLUP_H"                     "Primary_Pipeline_BLUP_Flag"
[17] "PEDIGREE_NAME_NON_RIB_C"    "PEDIGREE_NAME_C"            "PEDIGREE_BASE_C"            "PRE_CM_NAME_C"              "BRAND_C"                    "PRODUCT_NAME_ALIAS_C"       "CM_RM_C"                    "PROTECTION_C"              
[25] "CROP_TYPE_C"                "Check_Type"                 "common_check_flag"          "is_competitor"              "BLUP_C"                     "Trait_Value_Diff"           "Common_Protection_Flag"     "CROP_TYPE_H_C_Combine"     
[33] "CM_RM_Diff"                 "RM_DIFF_LESS_2_FLAG"        "Crop_Program"               "ADV_STATUS"                
> n <- nrow(df1)
> countries <- rep(c("United States of America", "Canada"), length.out = n)
> 
> df$COUNTRY <- countries
Error in set(x, j = name, value = value) : 
  Supplied 925461 items to be assigned to 2954885 items of column 'COUNTRY'. If you wish to 'recycle' the RHS please use rep() to make this intent clear to readers of your code.