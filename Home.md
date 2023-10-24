if (params$country == "usa") {
    # us products tested in US only
    dfS.all <- dfS.usa[Brand_Abbrev_C %in% c('PIO','SYN')]
    dfS.all[,c('win_rate_sls') := sum(Win_Lose)/length(Win_Lose)*100, by = c('Product_Stage_H','CM_Trait_H')]
    dfS.all <- unique(dfS.all[, list(win_rate_sls, Product_Stage_H, CM_Trait_H)])
} else if (params$country == "canada") {
    dfS.all <- copy(dfS.can)
    dfS.all[,c('win_rate_sls') := sum(Win_Lose)/length(Win_Lose)*100, by = c('Product_Stage_H','CM_Trait_H')]
    dfS.all <- unique(dfS.all[, list(win_rate_sls, Product_Stage_H, CM_Trait_H)])
} else {
    stop("Invalid country specified.")
}

gnad_plot <- generate_breeding_win_rate_by_protection(dfS.all) + ggtitle(paste0("Overall Soybean Win Rates vs All Competitors across All Traits Package for ", toupper(params$country)))
print(gnad_plot)