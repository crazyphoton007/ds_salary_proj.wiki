> if (nrow(df_common_checks) == 0) {
+     stop("df_common_checks is empty. Check df_yield and filtering conditions.")
+ }
> table(df$TRAIT_CODE)

GYLD_BE  MST_BE 
 514233  534342 
> table(df$TRIAL_TYPE)

   Tall 
1048575 
> table(df$EXP_STAGE_REF_ID
+ )

    CM    PS1    PS2 
  4390 802278 241907 
> table(df$RM_DIFF_LESS_2_FLAG)

   TRUE 
1048575 
> table(df$CM_Trait_Matched_Flag)

   TRUE 
1048575

> df_ps34
Empty data.table (0 rows and 61 cols): EXP_STAGE_REF_ID,PEDIGREE_NAME_H,TEST_SET_ID,SET_FIELD_NAME,TRAIT_CODE,COUNTRY...


> if (nrow(df_gyld_be) == 0) stop("No data for TRAIT_CODE == 'GYLD_BE'")
> if (nrow(df_tall) == 0) stop("No 'Tall' data in df_gyld_be")
> if (nrow(df_ps123) == 0) stop("No PS1, PS2, PS2.5 data in df_tall")
> if (nrow(df_ps34) == 0) stop("No PS3, PS4 data with specified flags in df_tall")
Error: No PS3, PS4 data with specified flags in df_tall


