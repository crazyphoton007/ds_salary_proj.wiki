> sum(is.na(df_winrate_common_checks_toppct_p3_p4$PRODUCT_STAGE_H))
[1] 0
> sum(is.na(df_winrate_common_checks_toppct_p3_p4$MARKET))
[1] 0
> str(df_winrate_common_checks_toppct_p3_p4)
Classes ‘data.table’ and 'data.frame':	0 obs. of  3 variables:
 $ MARKET         : Factor w/ 12 levels "RM120","RM115",..: 
 $ PRODUCT_STAGE_H: chr 
 $ win_rate_before: num 
 - attr(*, ".internal.selfref")=<externalptr> 
> summary(df_winrate_common_checks_toppct_p3_p4$MARKET)
  RM120   RM115   RM110   RM105   RM100   RM095   RM090   RM085   RM080   RM075   RM070 Overall 
      0       0       0       0       0       0       0       0       0       0       0       0 
> summary(df_winrate_common_checks_toppct_p3_p4$PRODUCT_STAGE_H)
   Length     Class      Mode 
        0 character character 
> table(df_winrate_common_checks_toppct_p3_p4$MARKET)

  RM120   RM115   RM110   RM105   RM100   RM095   RM090   RM085   RM080   RM075   RM070 Overall 
      0       0       0       0       0       0       0       0       0       0       0       0 
> table(df_winrate_common_checks_toppct_p3_p4$PRODUCT_STAGE_H)
< table of extent 0 >
> if (nrow(df_winrate_common_checks_toppct_p3_p4) == 0) {}
NULL
> if (nrow(df_winrate_common_checks_toppct_p3_p4) == 0) {
+     stop("the subset frame has no rows, check filtering condition")
+ }
Error: the subset frame has no rows, check filtering condition