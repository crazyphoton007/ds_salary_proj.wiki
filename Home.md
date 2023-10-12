yr01_plot <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  if (nrow(dataframe) >= 1) {
    dataframe <- dataframe %>% 
      select(yld_delta, Prod_RM_Group, PROJECTED_AGE_H) %>% 
      pivot_wider(names_from = PROJECTED_AGE_H, values_from = yld_delta)
      
    dataframe$`0` <- if (!"0" %in% colnames(dataframe)) NA else dataframe$`0`
    dataframe$`1` <- if (!"1" %in% colnames(dataframe)) NA else dataframe$`1`
    
    dataframe <- dataframe %>% 
      pivot_longer(names_to = "PROJECTED_AGE_H", cols = c("0", "1"), values_to = "yld_delta")
  }

  p <- ggplot(dataframe, aes(y = yld_delta, x = Prod_RM_Group, fill = PROJECTED_AGE_H, label = round(yld_delta, 1))) +
    # [rest of the plotting code goes here, similar to your previous block]

  return(p)
}

Prod_plot <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  p1 <- ggplot(dataframe, aes(y = yld_adv_sls, x = PRODUCT_NAME_Alias_H, fill = comp_grp, label = round(yld_adv_sls, 1))) +
    coord_cartesian(ylim = c(ymin, ymax)) +
    # [rest of the plotting code, similar to your previous block]

  return(p1)
}
