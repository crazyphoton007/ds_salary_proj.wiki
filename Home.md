   MARKET CROP_TYPE NUM_HEAD     PROD_NAME
 1:  RM115     Short       40    RV6210TVX2
 2:  RM115     Short       40    RW5728WHU2
 3:  RM115      Tall       42   DKC63-91RIB
 4:  RM115      Tall       42      DKC64-21
 5:  RM110     Short       67    RT5575TVX2
 6:  RM110     Short       67    RV6205TVX4
 7:  RM110      Tall      120    210-46VT2P
 8:  RM110      Tall      120   DKC59-81RIB
 9:  RM110      Tall      120   DKC59-82RIB
10:  RM110      Tall      120      DKC62-89
11:  RM105     Short      108    RW5230WTE1
12:  RM105     Short      108    RW5313WTE1
13:  RM105     Short      108    RW5419KTF1
14:  RM105     Short      108    RW5520WTE1
15:  RM105      Tall       59      DKC56-26
16:  RM105      Tall       59   DKC56-65RIB
17:  RM100      Tall       19 199-45VT2PRIB


if (nrow(df.ordered) == 0) {
  print(paste("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", ")))
} else {
  kable(df.ordered, caption = "List of Products as Checks", booktabs = TRUE, align = 'c') %>%
    column_spec(1, bold = T) %>%
    column_spec(2, width = "8em") %>%
    column_spec(3, width = "8em") %>%
    column_spec(4, width = "8em", border_right = TRUE) %>%
    
  collapse_rows(columns = c(1, 2, 3), latex_hline = "major", valign ="top") %>%
  kable_styling(bootstrap_options = c("striped"), position = "center", latex_options = "repeat_header")
}