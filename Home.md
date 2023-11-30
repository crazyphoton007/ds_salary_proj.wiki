dfS.gad <- dfS.usa[CM_Trait_Matched_Flag == T & Brand_Abbrev_C == 'PIO']
dfS.gad[,c('win_rate_sls') :=sum(Win_Lose)/length(Win_Lose)*100,by = c('Product_Stage_H','CM_Trait_H') ]
dfS.gad <- unique(dfS.gad[,list(win_rate_sls,Product_Stage_H,CM_Trait_H)])

  win_rate_sls Product_Stage_H CM_Trait_H
1:     38.21656              PR       RR2X
2:     54.38532              PR         XF
3:     61.64360              ND         XF
4:     53.81589              PR  ENLIST E3