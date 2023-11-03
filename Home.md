generate_year_summary_tables_moisture <- function(dataframe) {
  dataframe_yr01 <- dataframe[PROJECTED_AGE_H %in% c(0, 1)]
  dataframe_yr01[,c('yld_delta','win_rate_sls','data_points','moisture_adv_sls','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),mean(MST_Diff, na.rm = TRUE),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
         by =c('Prod_RM_Group','PROJECTED_AGE_H')]
  dataframe_yr01 <- unique(dataframe_yr01[, list(Prod_RM_Group,PROJECTED_AGE_H,yld_delta,win_rate_sls, data_points,moisture_adv_sls, num_of_locations, check_yield)])
  dataframe_yr01$Prod_RM_Group <- as.factor(dataframe_yr01$Prod_RM_Group)
  dataframe_yr01$yld_delta <- round(dataframe_yr01$yld_delta,1) 
  dataframe_yr01$win_rate_sls <- round(dataframe_yr01$win_rate_sls,1)
  dataframe_yr01$moisture_adv_sls <- round(dataframe_yr01$moisture_adv_sls,1)
  dataframe_yr01$check_yield <- round(dataframe_yr01$check_yield,1)
  
  dataframe_yr01 <- dataframe_yr01[num_of_locations >10] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4)))
}