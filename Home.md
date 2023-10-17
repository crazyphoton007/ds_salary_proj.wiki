Quitting from lines 218-236 (integrated-breeding-daily-file.Rmd) 
Error in `[.data.table`(df, , .(adv = mean(Yield_Diff, na.rm = TRUE),  : 
  'by' appears to evaluate to column names but isn't c() or key(). Use by=list(...) if you can. Otherwise, by=evalgroup_cols1 should work. This is for efficiency so data.table can detect which columns are needed.
Calls: <Anonymous> ... eval -> eval -> calculate_stats -> [ -> [.data.table