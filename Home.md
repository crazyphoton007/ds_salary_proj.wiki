# Create a function to calculate measures
calculate_measures <- function(data) {
    return(data[, .(yld_delta = mean(Yield_Diff),
                    num_locations = length(unique(FIELD_ID)),
                    ind_comparisons = length(Yield_H),
                    unique_comparisons = length(unique(paste(Product_H, Product_C))))])
}

# Apply function for different subsets of the data
df.gad.rm <- calculate_measures(dfS.gad1)[, by=c('Prod_RM_Group', 'Product_Stage_H')]

df.gad.all <- calculate_measures(dfS.gad1)[, by='Product_Stage_H']
df.gad.all$Prod_RM_Group <- 'Overall'

df.gadtab <- calculate_measures(dfS.gad1)[, by='Prod_RM_Group']

# Combine data frames
df.gad <- rbind(df.gad.rm, df.gad.all)
