# Specify your csv file and output txt file names
input_csv_filename <- 'input.csv'
output_txt_filename <- 'output.txt'

# Read the CSV file into a data frame
data <- read.csv(input_csv_filename, stringsAsFactors = FALSE)

# Convert the data frame to a character matrix
data_matrix <- as.matrix(data)

# Save the character matrix to a TXT file
write.table(data_matrix, output_txt_filename, sep = " ", row.names = FALSE, col.names = FALSE, quote = FALSE)

cat(paste(input_csv_filename, "has been converted to", output_txt_filename, ".\n"))
