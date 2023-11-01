# Calculate the 'Num of Comparisons' for the 'Total' row
total_comparisons <- sum(.df.yld$Num_of_Comparisons)

# Calculate the 'Win Percentage' for the 'Total' row
total_win_percentage <- (sum(.df.yld$Won) / total_comparisons) * 100

# Adjust the calculation for the 'Total' row in your data frame creation
.df.total <- list("Total", sum(.df.yld$Num_of_Locs), total_comparisons, sum(.df.yld$Won), mean(.df.yld$Check_Yield), mean(.df.yld$Yield_Advantage), total_win_percentage)
