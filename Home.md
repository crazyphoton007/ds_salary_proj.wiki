compute_summary <- function(data, trait_package, group_var) {
  # Subsetting the data
  df_out <- subset(data, Trait_Package == trait_package)
  
  # Factorizing and ordering
  df_out[, Prod_RM_Group := factor(Prod_RM_Group, ordered = TRUE, 
                                   levels = c("70", "75", "80", "85", "90","95", "100", "105", "110", "115", "120"))]
  df_out <- df_out[order(Prod_RM_Group), ]
  
  # Computing summary statistics based on group_var
  if (group_var == "both") {
    df_out <- df_out[, c('adv','num_locations','unique_comparisons','ind_comparisons') := 
                     list(mean(Yield_Diff, na.rm = TRUE), 
                          length(unique(FIELD_NAME)), length(unique(paste(Product_H,Product_C))),
                          .N),
                     by = c('Prod_RM_Group','Product_Stage_H')]
    df_out <- unique(df_out[, list(Prod_RM_Group, Product_Stage_H, adv,num_locations,unique_comparisons,ind_comparisons)])
  } else if (group_var == "single") {
    df_out <- df_out[, c('adv','num_locations','unique_comparisons','ind_comparisons') := 
                     list(mean(Yield_Diff, na.rm = TRUE), 
                          length(unique(FIELD_NAME)), length(unique(paste(Product_H,Product_C))),
                          .N),
                     by = 'Prod_RM_Group']
    df_out <- unique(df_out[, list(Prod_RM_Group,adv,num_locations,unique_comparisons,ind_comparisons)])
  }
  return(df_out)
}

# Usage:
df2p <- compute_summary(df, "Above&Below", "both")
df2t <- compute_summary(df, "Above&Below", "single")
df3p <- compute_summary(df, "Above", "both")
df3t <- compute_summary(df, "Above", "single")
