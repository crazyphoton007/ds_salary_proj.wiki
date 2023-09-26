# Filter out file names containing this_week for the specified year
matched_files <- grep(this_week, list_objects$Key, value = TRUE)
print(matched_files) # Adding this line to print and verify matched files
