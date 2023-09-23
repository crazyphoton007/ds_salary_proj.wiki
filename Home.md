package_data <- installed.packages()[,c("Package", "Version")]
write.csv(package_data, file="package_versions.csv", row.names=FALSE)


package_data <- read.csv("package_versions.csv", stringsAsFactors=FALSE)
for(i in 1:nrow(package_data)) {
    # Construct package version string
    pkg_version_string <- paste(package_data$Package[i], package_data$Version[i], sep="==")

    # Check if the package version is already installed
    if(!package_data$Package[i] %in% installed.packages()[,"Package"] || 
       package_data$Version[i] != as.character(installed.packages()[package_data$Package[i], "Version"])) {
        devtools::install_version(pkg = package_data$Package[i], version = package_data$Version[i])
    }
}
