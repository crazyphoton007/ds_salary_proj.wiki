calculate_measures <- function(data, by_cols) {
  data[, .(yld_delta = mean(Yield_Diff),
           num_locations = length(unique(FIELD_ID)),
           ind_comparisons = length(Yield_H),
           unique_comparisons = length(unique(paste(Product_H, Product_C)))
  ), by = by_cols]
}

# Function to preprocess data based on the country
get_country_data <- function(country, condition) {
  if (params$country == "usa") {
    df <- dfS.usa
  } else if (params$country == "can") {
    df <- dfS.can
  } else {
    stop("Invalid country specified.")
  }
  if (!is.null(condition)) {
    df <- df[condition, ]
  }
  return(df)
}

# Apply functions for different subsets of the data

# For gad1
dfS.gad1 <- get_country_data(params$country, NULL)
df.gad.rm <- calculate_measures(dfS.gad1, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad.all <- calculate_measures(dfS.gad1, by_cols = 'Product_Stage_H')
df.gad.all$Prod_RM_Group <- 'Overall'
df.gadtab <- calculate_measures(dfS.gad1, by_cols = 'Prod_RM_Group')
df.gad <- rbind(df.gad.rm, df.gad.all)