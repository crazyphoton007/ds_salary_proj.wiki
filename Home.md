df_common_checks_rm70_85_combined <- df_common_checks_rm70_85_table %>%
                                      group_by(MARKET) %>%
                                      arrange(BASE_PEDIGREE_REBUILD_C) %>%
                                      summarise_each(funs(toString(unique(.))))