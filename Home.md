 common.df <- df_yield_to_use[COMMON_CHECK_FLAG == 'TRUE']
 common.df[, NUM_HEAD := length(unique(BASE_PEDIGREE_REBUILD_H)), by = "MARKET"]
 
 common.check.p.counts <- unique(common.df[!(is.na(BASE_PEDIGREE_REBUILD_C) | is.na(PRODUCT_NAME_NON_RIB_C)),
                        list(MARKET, NUM_HEAD,BASE_PEDIGREE_REBUILD_C, PRODUCT_NAME_NON_RIB_C)])



df_common_checks_rm70_85_table <- common.check.p.counts[MARKET %in% c("RM070", "RM075", "RM080", "RM085")]
df_common_checks_rm90_100_table <- common.check.p.counts[MARKET %in% c("RM090", "RM095", "RM100")]
df_common_checks_rm105_120_table <- common.check.p.counts[MARKET %in% c("RM105", "RM110",  "RM115", "RM120")]

 
 poineer.df <- df_yield_to_use[BRAND_NAME_C == "PIONEER"]
 poineer.df[, NUM_HEAD := length(unique(BASE_PEDIGREE_REBUILD_H)), by = "MARKET"]
 
 df_pioneer_rm70_120_table <- unique(poineer.df[!(is.na(BASE_PEDIGREE_REBUILD_C) | is.na(PRODUCT_NAME_NON_RIB_C)),
                        list(MARKET, NUM_HEAD,BASE_PEDIGREE_REBUILD_C, PRODUCT_NAME_NON_RIB_C)])



if (nrow(df_common_checks_rm70_85_table) == 0) {
  print(paste("No product information of common checks available for", paste(c("RM070", "RM075", "RM080", "RM085"), collapse = ", ")))
} else {
  kable(df_common_checks_rm70_85_table, caption = "List of RM70-85 Products as Common Checks", booktabs = TRUE, longtable = T, align = 'c') %>%
  column_spec(1, bold = T) %>% 
  column_spec(2, width = "2cm") %>%
    column_spec(4, width = "4cm") %>% 
  collapse_rows(columns = c(1, 2, 3), latex_hline = "major", valign ="top") %>%
  kable_styling(bootstrap_options = c("striped"), position = "center", latex_options = "repeat_header")
}