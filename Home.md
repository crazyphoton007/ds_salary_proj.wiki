# Function to calculate measures
calculate_measures <- function(data, by_cols) {
    data[, .(yld_delta = mean(Yield_Diff),
             num_locations = length(unique(FIELD_ID)),
             ind_comparisons = length(Yield_H),
             unique_comparisons = length(unique(paste(Product_H, Product_C)))
            ), by = by_cols]
}

# Apply function for different subsets of the data
df.gad.rm <- calculate_measures(dfS.gad1, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))

df.gad.all <- calculate_measures(dfS.gad1, by_cols = 'Product_Stage_H')
df.gad.all$Prod_RM_Group <- 'Overall'

df.gadtab <- calculate_measures(dfS.gad1, by_cols = 'Prod_RM_Group')

# Combine data frames
df.gad <- rbind(df.gad.rm, df.gad.all)
