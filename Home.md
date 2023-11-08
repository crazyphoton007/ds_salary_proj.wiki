# Check for presence of expected levels or values
table(df$TRAIT_CODE)
table(df$TRIAL_TYPE)
table(df$EXP_STAGE_REF_ID)
table(df$RM_DIFF_LESS_2_FLAG)
table(df$CM_Trait_Matched_Flag)

# Check intermediate subsets
df_gyld_be <- df[TRAIT_CODE == "GYLD_BE"]
df_tall <- df_gyld_be[TRIAL_TYPE == 'Tall']
df_ps123 <- df_tall[EXP_STAGE_REF_ID %in% c("PS1", "PS2", "PS2.5")]
df_ps34 <- df_tall[(EXP_STAGE_REF_ID %in% c("PS3", "PS4") & RM_DIFF_LESS_2_FLAG == 'TRUE' & CM_Trait_Matched_Flag == 'TRUE')]

# Ensure intermediate data frames are not empty
if (nrow(df_gyld_be) == 0) stop("No data for TRAIT_CODE == 'GYLD_BE'")
if (nrow(df_tall) == 0) stop("No 'Tall' data in df_gyld_be")
if (nrow(df_ps123) == 0) stop("No PS1, PS2, PS2.5 data in df_tall")
if (nrow(df_ps34) == 0) stop("No PS3, PS4 data with specified flags in df_tall")
