  # Correct the computation for Total row
  .df.total <- list("Total",
                    mean(.df.yld$Yield_Diff, na.rm = TRUE),
                    (sum(.df.yld$Win_Lose, na.rm = TRUE)/nrow(.df.yld)*100),   # Use nrow(.df.yld) instead of .N
                    nrow(.df.yld),   # Use nrow(.df.yld) for total count
                    sum(.df.yld$Win_Lose, na.rm = TRUE),
                    uniqueN(.df$BR_FIELD_NAME),   # Calculate unique locations for entire dataframe
                    mean(.df.yld$YIELD_H, na.rm = TRUE))
