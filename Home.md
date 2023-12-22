if (params$data_input == "blue") {
  blue_text <- paste(
    "NA Corn P1 - P4 pipeline performance report was created based on", params$year, 
    "standard breeding yield trial data. The report provides an overview of performance on newly tested and selected germplasm",
    "against Common commercial germplasm by Set relative maturity (RM) and product stage. The specific Common checks including",
    "Pioneer products in each RM group are listed in the report.",
    "\n\n**Calculation Methods:**",
    "\n\n* Data Generated using a test level (Same Set and Field) Head to Head analysis of the Head and Common Check",
    "and Pioneer products specified",
    "\n\n* The Standard Win Rate and Yield Advantage were calculated based on yield in P3 and P4 stages",
    "    + P3 Stage: Top 20% of all test entries against Common checks",
    "    + P4 Stage: Top 30% of all test entries against Common Checks",
    "\n\n* The yield advantage was calculated by a simple average of each individual comparison deviation with that RM",
    "and Product Stage and/or Protection group",
    "    + Average yield advantage comparing with Pioneer products in P3 and P4 stages only",
    "    + Average yield advantage comparing with Common commercial products in P1 - P4 stages",
    "\n\n* The win and lose were determined by individual comparison deviation between head and Check",
    "    + Win: If Head - Check > 0",
    "    + Lose: If Head - Check <= 0",
    "\n\n* The win rate was determined by win and total count ratio with that RM and Product Stage and/or Protection group",
    "    + Average win rate comparing with Pioneer products in P3 and P4 stages only",
    "    + Average win rate comparing with Common commercial products in P1 - P4 stages",
    "\n\n* %Yield data availability was calculated based on plots planted and plots harvested having yield data",
    "\n\n* Average test mean in Yield and Moisture was calculated by a simple average of TEST_MEAN",
    "\n\n* Only standard pipeline category is included, 'CONV' protection records are removed for PS3 and PS4",
    "\n\n* Canada is combined as a single product segment",
    "\n\n**Table Column Definitions:**",
    "\n\n* PRODUCT_STAGE = Experiment Stage defined for the DEFAULT pipelines in Horizon",
    "\n\n* ADVANCED_STAGE = Product stage advanced to",
    "\n\n* MARKET = Set Relative Maturity",
    "\n\n* NUM_HEAD = Number of unique head base pedigree name tested",
    "\n\n* PRODUCT_NAME_H = Name of Head product name tested",
    "\n\n* PRODUCT_NAME_C = Name of Check product name tested",
    sep = " "
  )
  
  wrapped_blue_text <- strwrap(blue_text, width=80)
  cat(wrapped_blue_text, sep="\n")

} else if (params$data_input == "blup") {
  blup_text <- paste(
    "This report, focusing exclusively on 'Blup Data', presents the NA Corn P1 - P4 pipeline performance,",
    "based on the", params$year, "standard breeding yield trial data.",
    sep = " "
  )
  
  wrapped_blup_text <- strwrap(blup_text, width=80)
  cat(wrapped_blup_text, sep="\n")
}
