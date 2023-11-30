Product_Country_Flag Year                       FIELD_ID Product_Country_Type_H EXPER_STAGE_REF_ID Product_H Brand_Abbrev_H  BRAND_H Product_Stage_H CM_RM_H
1:                  CAN 2023 Acton|Quebec / Québec|NAZ 2023     CHECK_INTERNAL_CAN                 P4 RB0791RXN             RB REGIONAL              PR     0.7
2:                  CAN 2023 Acton|Quebec / Québec|NAZ 2023     CHECK_INTERNAL_CAN                 P4 RB0791RXN             RB REGIONAL              PR     0.7
3:                  CAN 2023 Acton|Quebec / Québec|NAZ 2023     CHECK_INTERNAL_CAN                 P4 RB0791RXN             RB REGIONAL              PR     0.7
4:                  CAN 2023 Acton|Quebec / Québec|NAZ 2023     CHECK_INTERNAL_CAN                 P4 RB0791RXN             RB REGIONAL              PR     0.7
5:                  CAN 2023 Acton|Quebec / Québec|NAZ 2023     CHECK_INTERNAL_CAN                 P4 RB0791RXN             RB REGIONAL              PR     0.7
6:                  CAN 2023 Acton|Quebec / Québec|NAZ 2023     CHECK_INTERNAL_CAN                 P4 RB0791RXN             RB REGIONAL              PR     0.7
   CM_Trait_H FIELD_LONGITUDE FIELD_LATITUDE FIELD_NAME COUNTY           STATE COUNTRY  Yield_H PROJECTED_AGE_H Product_Country_Type_C Product_C Brand_Abbrev_C
1:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.00736              NA     CHECK_EXTERNAL_CAN   LIONR2X             MX
2:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.00736              NA     CHECK_EXTERNAL_CAN   NANOR2X            PRO
3:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.00736              NA     CHECK_EXTERNAL_CAN   P06A48X            PIO
4:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.00736              NA     CHECK_EXTERNAL_CAN PS0521XRN            PRI
5:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.00736              NA     CHECK_EXTERNAL_CAN  RAMAGEXF            SEC
6:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.00736              NA     CHECK_EXTERNAL_CAN SAVAGER2X            SEC
    BRAND_C Product_Stage_C CM_RM_C CM_Trait_C  Yield_C PROJECTED_AGE_C RM_Diff Yield_Diff Win_Lose Yld_Diff_Less15_flag CM_Trait_Matched_Flag Prod_RM_Group Loc_Field
1:   MAIZEX              CM     0.6       RR2X 53.66315              NA     0.1   4.344207        1                 TRUE                  TRUE            '0  NAZ 2023
2: Prograin              CM     0.6       RR2X 62.50188              NA     0.1  -4.494520        0                 TRUE                  TRUE            '0  NAZ 2023
3:  PIONEER              CM     0.6       RR2X 62.01248              NA     0.1  -4.005120        0                 TRUE                  TRUE            '0  NAZ 2023
4:    Pride              CM     0.5       RR2X 61.00440              NA     0.2  -2.997043        0                 TRUE                  TRUE            '0  NAZ 2023
5:    SECAN              CM     0.5         XF 53.26316              NA     0.2   4.744198        1                 TRUE                 FALSE            '0  NAZ 2023
6:    SECAN              CM     0.5       RR2X 49.65831              NA     0.2   8.349049        1                 TRUE                  TRUE            '0  NAZ 2023
    NA_ProdSegmt         updated_date
1: EASTERNCANADA Nov_29_2023_05_57_10
2: EASTERNCANADA Nov_29_2023_05_57_10
3: EASTERNCANADA Nov_29_2023_05_57_10
4: EASTERNCANADA Nov_29_2023_05_57_10
5: EASTERNCANADA Nov_29_2023_05_57_10
6: EASTERNCANADA Nov_29_2023_05_57_10

dfS.usa <- dfS[Product_Country_Flag == 'USA']
dfS.usa[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.usa[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+"))]
dfS.usa[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y2"))]

 Product_Country_Flag Year                       FIELD_ID Product_Country_Type_H EXPER_STAGE_REF_ID   Product_H Brand_Abbrev_H     BRAND_H Product_Stage_H CM_RM_H
1:                  USA 2023 Acton|Quebec / Québec|NAZ 2023      CHECK_INTERNAL_US                 P4 BCS0603XF23             CS CORN STATES              PR     0.4
2:                  USA 2023 Acton|Quebec / Québec|NAZ 2023      CHECK_INTERNAL_US                 P4 BCS0603XF23             CS CORN STATES              PR     0.4
3:                  USA 2023 Acton|Quebec / Québec|NAZ 2023      CHECK_INTERNAL_US                 P4   RB0791RXN             RB    REGIONAL              PR     0.7
4:                  USA 2023 Acton|Quebec / Québec|NAZ 2023      CHECK_INTERNAL_US                 P4      AG02X8             AG      ASGROW              PR     0.2
5:                  USA 2023 Acton|Quebec / Québec|NAZ 2023      CHECK_INTERNAL_US                 P4      AG02X8             AG      ASGROW              PR     0.2
6:                  USA 2023 Acton|Quebec / Québec|NAZ 2023      CHECK_INTERNAL_US                 P4  BCS0402X21             CS CORN STATES              PR     0.4
   CM_Trait_H FIELD_LONGITUDE FIELD_LATITUDE FIELD_NAME COUNTY           STATE COUNTRY  Yield_H PROJECTED_AGE_H Product_Country_Type_C Product_C Brand_Abbrev_C
1:         XF       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 56.82647              NA      CHECK_EXTERNAL_US   P03A26X            PIO
2:         XF       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 56.82647              NA      CHECK_EXTERNAL_US   P06A48X            PIO
3:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.00736              NA      CHECK_EXTERNAL_US   P06A48X            PIO
4:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 62.51796               6      CHECK_EXTERNAL_US   P00A75X            PIO
5:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 62.51796               6      CHECK_EXTERNAL_US   P03A26X            PIO
6:       RR2X       -72.60223       45.78564   NAZ 2023  Acton Quebec / Québec  Canada 58.71748              NA      CHECK_EXTERNAL_US   P03A26X            PIO
   BRAND_C Product_Stage_C CM_RM_C CM_Trait_C  Yield_C PROJECTED_AGE_C RM_Diff Yield_Diff Win_Lose Yld_Diff_Less15_flag CM_Trait_Matched_Flag Prod_RM_Group Loc_Field
1: PIONEER              CM     0.3       RR2X 58.17115              NA     0.1 -1.3446758        0                 TRUE                 FALSE             0  NAZ 2023
2: PIONEER              CM     0.6       RR2X 62.01248              NA    -0.2 -5.1860058        0                 TRUE                 FALSE             0  NAZ 2023
3: PIONEER              CM     0.6       RR2X 62.01248              NA     0.1 -4.0051201        0                 TRUE                  TRUE             0  NAZ 2023
4: PIONEER              CM     0.0       RR2X 53.93869              NA     0.2  8.5792724        1                 TRUE                  TRUE             0  NAZ 2023
5: PIONEER              CM     0.3       RR2X 58.17115              NA    -0.1  4.3468074        1                 TRUE                  TRUE             0  NAZ 2023
6: PIONEER              CM     0.3       RR2X 58.17115              NA     0.1  0.5463292        1                 TRUE                  TRUE             0  NAZ 2023
    NA_ProdSegmt         updated_date
1: EASTERNCANADA Nov_29_2023_05_57_10
2: EASTERNCANADA Nov_29_2023_05_57_10
3: EASTERNCANADA Nov_29_2023_05_57_10
4: EASTERNCANADA Nov_29_2023_05_57_10
5: EASTERNCANADA Nov_29_2023_05_57_10
6: EASTERNCANADA Nov_29_2023_05_57_10

