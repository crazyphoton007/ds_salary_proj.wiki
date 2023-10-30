Quitting from lines 364-393 (dynamic_soy_breeding.Rmd) 
Error in rbindlist(l, use.names, fill, idcol) : 
  Item 2 has 5 columns, inconsistent with item 1 which has 4 columns. To fill missing columns use fill=TRUE.
Calls: <Anonymous> ... eval_with_user_handlers -> eval -> eval -> rbind -> rbind -> rbindlist
In addition: Warning messages:
1: In do_once((if (is_R_CMD_check()) stop else warning)("The function xfun::isFALSE() will be deprecated in the future. Please ",  :
  The function xfun::isFALSE() will be deprecated in the future. Please consider using base::isFALSE(x) or identical(x, FALSE) instead.
2: In `[.data.table`(calculate_measures(dfS.gad1), , by = c("Prod_RM_Group",  :
  Ignoring by= because j= is not supplied
3: In `[.data.table`(calculate_measures(dfS.gad1), , by = c("Prod_RM_Group",  :
  i and j are both missing so ignoring the other arguments. This warning will be upgraded to error in future.
4: In `[.data.table`(calculate_measures(dfS.gad1), , by = "Product_Stage_H") :
  Ignoring by= because j= is not supplied
5: In `[.data.table`(calculate_measures(dfS.gad1), , by = "Product_Stage_H") :
  i and j are both missing so ignoring the other arguments. This warning will be upgraded to error in future.
6: In `[.data.table`(calculate_measures(dfS.gad1), , by = "Prod_RM_Group") :
  Ignoring by= because j= is not supplied
7: In `[.data.table`(calculate_measures(dfS.gad1), , by = "Prod_RM_Group") :
  i and j are both missing so ignoring the other arguments. This warning will be upgraded to error in future.