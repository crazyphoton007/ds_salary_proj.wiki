df_pioneer <- df_yield %>% 
  filter(
    BRAND_NAME_C =="PIONEER",
    EXP_STAGE_REF_ID %in% c("PS3", "PS4"),
    RM_DIFF_LESS_2_FLAG == TRUE, # include records rm difference less than 2 days for P3 and P4 
    CM_Trait_Matched_Flag == TRUE
  ) %>% 
  select(c(MARKET, PRODUCT_STAGE_H, ADV_STATUS, PROTECTION_H, YIELD_ADVANTAGE, TRAIT_VALUE_DIFF))

df_yield_pioneer_before <- df_pioneer %>% 
  group_by(MARKET, PRODUCT_STAGE_H) %>% 
  summarise(yield_delta_mean_before = mean(TRAIT_VALUE_DIFF)) %>% 
  ungroup()
 
df_yield_pioneer_after <- df_pioneer %>% 
  filter(ADV_STATUS != "",
         ADV_STATUS != "DROP",
         ADV_STATUS != "HOLD"
         #,ADV_STATUS != 'ND2023'
         ) %>% 
  group_by(MARKET, ADV_STATUS) %>% 
  summarise(yield_delta_mean_after = mean(TRAIT_VALUE_DIFF)) %>% 
  ungroup() %>% 
  filter(!is.na(MARKET)) %>% 
  mutate(ADV_STATUS = as.character(ADV_STATUS))
 
df_yield_pioneer_before_after <- df_yield_pioneer_before %>% 
  full_join(df_yield_pioneer_after, by = c("MARKET" = "MARKET", "PRODUCT_STAGE_H" = "ADV_STATUS")) %>% 
  rename(PRODUCT_STAGE = yield_delta_mean_before,
         ADVANCED_STAGE = yield_delta_mean_after,
         STAGE = PRODUCT_STAGE_H) %>% 
  gather(key = "before_after_stage", value = "yield_advantage", PRODUCT_STAGE, ADVANCED_STAGE) %>% 
  mutate(
    STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", "CM"))
  )