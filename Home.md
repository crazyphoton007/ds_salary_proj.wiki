if (params$country == "usa") {
    # us products tested in US only
    dfS.all <- dfS.usa[Brand_Abbrev_C %in% c('PIO','SYN')]
    dfS.all[,c('win_rate_sls') := sum(Win_Lose)/length(Win_Lose)*100, by = c('Product_Stage_H','CM_Trait_H')]
    dfS.all <- unique(dfS.all[, list(win_rate_sls, Product_Stage_H, CM_Trait_H)])
} else if (params$country == "can") {
    dfS.all <- copy(dfS.can)
    dfS.all[,c('win_rate_sls') := sum(Win_Lose)/length(Win_Lose)*100, by = c('Product_Stage_H','CM_Trait_H')]
    dfS.all <- unique(dfS.all[, list(win_rate_sls, Product_Stage_H, CM_Trait_H)])
} else {
    stop("Invalid country specified.")
}
