# Access the 'RM' data table
rm_table <- summary_tables_all_traits_three_years$RM

# Make sure 'Prod_RM_Group' is treated as numeric if it's not already
# If it's a factor or character, you may need to convert it
rm_table$Prod_RM_Group <- as.numeric(as.character(rm_table$Prod_RM_Group))

# Handle NA values in 'Prod_RM_Group' if necessary
rm_table_sorted <- rm_table[order(rm_table$Prod_RM_Group, na.last = TRUE), ]

# Get the top 10 rows
top10_rm <- head(rm_table_sorted, 10)

# Display the result
print(top10_rm)
