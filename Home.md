ubuntu@run-651af74c5551bb44a91004e1-qqw6t:/mnt$ Rscript run-report-commercial-file.R 2023 commercial-report_1_3_with_comments
Loading required package: ggplot2
System has not been booted with systemd as init system (PID 1). Can't operate.
Failed to create bus connection: Host is down
── Attaching packages ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── tidyverse 1.2.1 ──
✔ tibble  3.2.1     ✔ purrr   0.3.2
✔ tidyr   1.1.2     ✔ dplyr   1.0.2
✔ readr   1.3.1     ✔ stringr 1.4.0
✔ tibble  3.2.1     ✔ forcats 0.5.2
── Conflicts ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── tidyverse_conflicts() ──
✖ dplyr::filter() masks stats::filter()
✖ dplyr::lag()    masks stats::lag()
Warning message:
In system("timedatectl", intern = TRUE) :
  running command 'timedatectl' had status 1

Attaching package: ‘data.table’

The following objects are masked from ‘package:dplyr’:

    between, first, last

The following object is masked from ‘package:purrr’:

    transpose

[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"
[1] "Vikas take a look on the value 0 is: file_name"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"
[1] "Vikas take a look on the value 1 is: file_name_previous"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"
[1] "Vikas take a look on the value 2 is: file_name_previous_2years"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Sep_22_2020_week00.csv"
[1] "Vikas take a look on the value 3 is: file_name_previous_3years"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/TD_2019_Corn_H2H_Report_Sep_18_2019_week00.csv"
[1] "Vikas take a look on the value 4 is: file_name_previous_4years"
Error in paste0("NA_", current_year, "_Corn_Commercial_Product_Performance_Report_",  : 
  object 'this_week' not found
Execution halted
ubuntu@run-651af74c5551bb44a91004e1-qqw6t:/mnt$