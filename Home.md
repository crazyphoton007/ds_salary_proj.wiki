# Based on user choice, process data and render the Rmd

if (choice == "commercial-report1_3_with_comments") {
    df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_3_Flag == T | RM_Diff_3_Flag == 'TRUE')]
    rmarkdown::render("commercial-report1_3_with_comments.Rmd")

} else if (choice == "commercial-report1_3_without_comments") {
    df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_3_Flag == T | RM_Diff_3_Flag == 'TRUE')]
    rmarkdown::render("commercial-report1_3_without_comments.Rmd")

} else if (choice == "commercial-report2_2_with_comments") {
    df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
    rmarkdown::render("commercial-report2_2_with_comments.Rmd")

} else if (choice == "commercial-report2_2_without_comments") {
    df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
    rmarkdown::render("commercial-report2_2_without_comments.Rmd")

} else {
    cat("Invalid choice. Please enter a valid report type.\n")
}
