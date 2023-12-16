library(data.table)
library(dplyr)

# Read the gpp_file into a data.table
gpp_file_path <- file.path(app_dir, gpp_file)
in_df_0 <- fread(gpp_file_path, na.strings = c('')) %>%
    .[!(product %chin% c('NO-DATA'))] %>%
    .[, `:=`(rm = ifelse(is.na(rm), NA, rm),
             region = ifelse(is.na(region), 'NA', region),
             num_value = v_trait)] %>%
    .[, planting_year := as.character(planting_year)]

# Standardize column names to uppercase
unify_column_name(in_df_0, 'u')

# Merge with product_trait_df
# Ensure product_trait_df is read and available in the environment
in_df <- merge(in_df_0, product_trait_df, by = c('REGION', 'CROP', 'PRODUCT'), all.x = TRUE)

# Define choice columns
choice_column_v <- c('CROP', 'PLANTING_YEAR', 'SEASON', 'STAGE', 'REGION', 'TRAIT', 'V_TRAIT', 'COUNTRY', 'STATE', 'COUNTY', 'OWNERS', 'HOMESITE_NAME', 'FIELD_NAME', 'RM', 'BRAND_NAME', 'PRODUCT')

# Subset the data
choice_df <- in_df_0[, ..choice_column_v]
setkey(choice_df)
choice_df <- unique(choice_df)

# Default values
default_crop <- 'Corn'
default_region <- 'NA'
default_country <- "United States of America"

# Node name processing
nodename <- gsub("-", "_", Sys.info()[['nodename']])
