ubuntu@run-6552e39e6d33665c933b7545-59mbl:/mnt$ Rscript run_short.R blue 2023
Loading required package: ggplot2
System has not been booted with systemd as init system (PID 1). Can't operate.
Failed to create bus connection: Host is down
── Attaching packages ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── tidyverse 1.2.1 ──
✔ tibble  3.1.8     ✔ purrr   0.3.5
✔ tidyr   1.2.1     ✔ dplyr   1.0.2
✔ readr   2.1.3     ✔ stringr 1.4.1
✔ tibble  3.1.8     ✔ forcats 0.5.2
── Conflicts ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── tidyverse_conflicts() ──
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

Error in knit_params_get(input_lines, params) : 
  render params not declared in YAML: data_input
Calls: <Anonymous> -> knit_params_get
Execution halted