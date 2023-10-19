summarize_data <- function(data, trait_package, by_cols){
  df_temp <- subset(data, Trait_Package == trait_package)
  
  df_temp[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, 
                                    levels = c("70", "75", "80", "85", "90", "95", "100", 
                                               "105", "110", "115", "120"))]
  df_temp <- df_temp[order(Prod_RM_Group)]
  
  df_out <- df_temp[, c('adv', 'num_locations', 'unique_comparisons', 'ind_comparisons') := 
                      list(mean(Yield_Diff, na.rm = TRUE), 
                           length(unique(FIELD_NAME)),
                           length(unique(paste(Product_H, Product_C))),
                           .N), 
                    by = by_cols]
  
  df_out <- unique(df_out)
  return(df_out)
}
