# Adjust the calculation for the 'Total' row
.df.total <- list("Total",mean(.df.yld$Yield_Diff),
                  ifelse(length(.df.yld$Win_Lose)==0, NA, (sum(.df.yld$Win_Lose)/length(.df.yld$Win_Lose)*100)),
                  sum(.df.yld$Win_Lose), # This is the total count for 'Num of Locs'
                  length(unique(.df.yld$BR_FIELD_NAME)),
                  mean(.df.yld$YIELD_H))
