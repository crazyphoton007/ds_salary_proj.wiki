.df.total <- list("Total",
                    mean(.df.yld$Yield_Diff, na.rm = TRUE),
                    (sum(.df.yld$Win_Lose, na.rm = TRUE)/.N*100),
                    .N,
                    sum(.df.yld$Win_Lose, na.rm = TRUE),
                    uniqueN(.df.yld$BR_FIELD_NAME),
                    mean(.df.yld$YIELD_H, na.rm = TRUE))