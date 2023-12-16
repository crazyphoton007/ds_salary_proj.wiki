put_latest <- function (fileName,app_dir) {
  
    targetBucket<-'bay-breeding-np-nadit-635590664227'
    targetPath <- '/applications/R_SHINY/product_performance'
    
    savedObject <- paste0(app_dir,'/',fileName)
    targetObject <- paste0(targetPath,'/',fileName)

    last_modified <- as.character(file.info(savedObject)$ctime)
    
    timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
    
    if(file.exists(timestampfile)) {
        old_last_modified<-readLines(timestampfile)
    } else {
        old_last_modified<-''
    }
    
    if (! identical(last_modified,old_last_modified) ) {
        
        # put file to s3
        retryCount<-0
        uploadStatus<-FALSE
        
        while ( retryCount < 5 & uploadStatus==FALSE) {
            uploadStatus<-put_object(file = savedObject,
                                     object = targetObject,
                                     bucket = targetBucket,
                                     headers = list(`x-amz-server-side-encryption` = 'AES256'))
            
            retryCount<-retryCount+1
            write(last_modified,file=timestampfile,ncolumns=1,append=FALSE,sep="")
        }
    }
    
    if (uploadStatus == FALSE) {
        print(paste0("Upload problem"))
    }
}
