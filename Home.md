setDT(.df)[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]


.df.yld <- data.table(.df %>% filter(Yld_Diff_Less15_flag == T))
  .df.total <- list("Total",mean(.df.yld$Yield_Diff),(sum(.df.yld$Win_Lose)/length(.df.yld$Win_Lose)*100),
                 length(.df.yld$Yield_Diff),sum(.df.yld$Win_Lose),length(unique(.df.yld$BR_FIELD_NAME)),
                 mean(.df.yld$YIELD_H))
  .df.yld[,c('yld_adv_sls','win_rate_sls','data_points','comparisons_won','num_of_locations','check_yield') := 
         list(mean(Yield_Diff, na.rm = TRUE), 
              sum(Win_Lose)/length(Win_Lose)*100,
              length(Yield_Diff),sum(Win_Lose),length(unique(BR_FIELD_NAME)),mean(YIELD_H)),
          by = 'REGION_NAME']
  .df.sls <- unique(.df.yld[, list(REGION_NAME, yld_adv_sls,win_rate_sls, data_points,comparisons_won, num_of_locations, check_yield)])
  .df.sls <- rbind(.df.sls,.df.total)
  .df.sls$yld_adv_sls <- round(.df.sls$yld_adv_sls,1) 
  .df.sls$win_rate_sls <- round(.df.sls$win_rate_sls,1)
  .df.sls$check_yield <- round(.df.sls$check_yield,1)
  .df.sls<- .df.sls[num_of_locations >=5] %>% mutate(comp_grp = cut(num_of_locations,breaks=c(5,11,26,51,100,999999999),include.lowest = T, labels = c(1,2,3,4,5)))