put_latest <- function(fileName, app_dir) {
    targetBucket <- 'bay-breeding-np-nadit-635590664227'
    targetPath <- '/applications/R_SHINY/product_performance'

    savedObject <- file.path(app_dir, fileName)
    targetObject <- file.path(targetPath, fileName)

    last_modified <- as.character(file.info(savedObject)$ctime)

    timestampfile <- file.path(app_dir, paste0(fileName, "_last_modified_", ".txt"))

    old_last_modified <- if (file.exists(timestampfile)) {
        readLines(timestampfile)
    } else {
        ''
    }

    if (!identical(last_modified, old_last_modified)) {
        retryCount <- 0
        uploadStatus <- FALSE

        while (retryCount < 5 && !uploadStatus) {
            tryCatch({
                uploadStatus <- put_object(file = savedObject,
                                           object = targetObject,
                                           bucket = targetBucket,
                                           headers = list(`x-amz-server-side-encryption` = 'AES256'))
                if (uploadStatus) {
                    write(last_modified, file = timestampfile, ncolumns = 1, append = FALSE, sep = "")
                }
            }, error = function(e) {
                message("Upload attempt ", retryCount + 1, " failed: ", e$message)
            })

            retryCount <- retryCount + 1
        }

        if (!uploadStatus) {
            stop("Failed to upload after 5 attempts.")
        }
    }
}
