library(data.table)
library(knitr)
library(kableExtra)

generate_breeding_product_lists_by_productRM_table <- function(dataframe, country) {
  
  setDT(dataframe) # Convert dataframe to data.table
  
  # Unique values for df21
  df21 <- unique(dataframe[, .(Prod_RM_Group, Product_Stage_H, Product_H)])
  
  # Combine Product_H
  df21[, Product_H_combined := paste(Product_H, collapse = "\n"), by = .(Prod_RM_Group, Product_Stage_H)]
  df21[, Product_H := NULL]
  df21 <- unique(df21)

  # Unique values for df22
  df22 <- unique(dataframe[, .(Prod_RM_Group, Product_Stage_H, Product_C)])
  
  # Combine Product_C
  df22[, Product_C_combined := paste(Product_C, collapse = "\n"), by = .(Prod_RM_Group, Product_Stage_H)]
  df22[, Product_C := NULL]
  df22 <- unique(df22)
  
  # Merge df21 and df22
  df23 <- merge(df21, df22, by = c("Prod_RM_Group", "Product_Stage_H"))
  
  # Order by Prod_RM_Group and Product_Stage_H and assign to df24
  df24 <- df23[order(Prod_RM_Group, Product_Stage_H)]
  setnames(df24, old = c("Product_H_combined", "Product_C_combined"), new = c("Head", "Comparison"))
  
  country <- tolower(country)
  
  if (country == "usa") {
    setnames(df24, old = c("Prod_RM_Group", "Product_Stage_H"),
             new = c("RM Group", "Product Type"))
    col1_width <- "7em"
    col2_width <- "4em"
    col3_width <- "7.5em"
    col4_width <- "8em"
  } else {
    setnames(df24, old = c("Prod_RM_Group", "Product_Stage_H"),
             new = c("Product RM Group", "Product Type"))
    col1_width <- "7em"
    col2_width <- "4em"
    col3_width <- "8em"
    col4_width <- "8em"
  }
  
  if (nrow(df24) == 0) {
    cat("No data available by product RM and product type")
  } else {
    # Continue with kable as is, because it is specific to knitting output
    # The kable related code remains unchanged.
  }
}


pivot_yield_advantage_table <- function(dataframe) {
  setDT(dataframe) # Convert dataframe to data.table
  
  # Wider format
  wider_dataframe <- dcast(dataframe, Prod_RM_Group + Product_Stage_H ~ Product_Stage_H, value.var = "yld_delta")
  
  # Longer format
  new_dataframe <- melt(wider_dataframe, id.vars = c("Prod_RM_Group", "Product_Stage_H"), variable.name = "Product_Stage_H", value.name = "yld_delta")
  
  return(new_dataframe)
}
