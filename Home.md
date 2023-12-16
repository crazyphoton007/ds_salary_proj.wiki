get_latest <- function(fileName, app_dir) {
    # Constants for S3 bucket and path
    targetBucket <- 'bay-breeding-np-nadit-635590664227'
    targetPath <- '/applications/R_SHINY/product_performance'

    # Construct file paths
    savedObject <- file.path(app_dir, fileName)
    targetObject <- file.path(targetPath, fileName)

    # Error handling for S3 object retrieval
    tryCatch({
        h <- head_object(targetObject, bucket = targetBucket)
    }, error = function(e) {
        stop("Failed to retrieve object head from S3: ", e$message)
    })

    # Extract last modified timestamp
    last_modified <- unlist(list(attributes(h)[["last-modified"]]))

    # Construct path for the timestamp file
    timestampfile <- file.path(app_dir, paste0(fileName, "_last_modified_", ".txt"))

    # Read last modified time from the local file
    old_last_modified <- if (file.exists(timestampfile)) {
        readLines(timestampfile)
    } else {
        ''
    }

    # Update local file if the timestamp differs
    if (!identical(last_modified, old_last_modified)) {
        tryCatch({
            save_object(targetObject, bucket = targetBucket, file = savedObject)
            write(last_modified, file = timestampfile, ncolumns = 1, append = FALSE, sep = "")
        }, error = function(e) {
            stop("Failed to update local file from S3: ", e$message)
        })
    }
}
