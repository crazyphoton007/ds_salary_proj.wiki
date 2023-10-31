...
.df.total <- list("Total", sum(.df.yld$Num_of_Locs, na.rm = TRUE),
                 sum(.df.yld$Num_of_Comparisons, na.rm = TRUE),
                 sum(.df.yld$Comparisons_Won, na.rm = TRUE),
                 mean(.df.yld$Check_Yield, na.rm = TRUE),
                 mean(.df.yld$Yield_Advantage, na.rm = TRUE),
                 (sum(.df.yld$Comparisons_Won, na.rm = TRUE) / sum(.df.yld$Num_of_Comparisons, na.rm = TRUE) * 100))
...
