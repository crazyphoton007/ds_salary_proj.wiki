```{r}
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

```
Quitting from lines 450-458 (dynamic_soy_breeding.Rmd) 
Error in get_country_data(params$country, CM_Trait_Matched_Flag == T) : 
  object 'CM_Trait_Matched_Flag' not found
Calls: <Anonymous> ... eval_with_user_handlers -> eval -> eval -> get_country_data



```{r}
# Check the country parameter
dfS.gad2 <- get_country_data(params$country, CM_Trait_Matched_Flag == T)
df.gad2.rm <- calculate_measures(dfS.gad2, by_cols = c('Prod_RM_Group', 'Product_Stage_H'))
df.gad2.all <- calculate_measures(dfS.gad2, by_cols = 'Product_Stage_H')
df.gad2.all$Prod_RM_Group <- 'Overall'
df.gadtab1 <- calculate_measures(dfS.gad2, by_cols = 'Prod_RM_Group')
df.gad2 <- rbind(df.gad2.rm, df.gad2.all)

```