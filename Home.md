calculate_measures <- function(data, by_cols) {
  data.table:::[data, .(yld_delta = mean(Yield_Diff),
           num_locations = length(unique(FIELD_ID)),
           ind_comparisons = length(Yield_H),
           unique_comparisons = length(unique(paste(Product_H, Product_C)))
  ), by = by_cols]
}
