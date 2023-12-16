get_latest(log_file,app_dir)

get_latest <- function (fileName,app_dir) {
    
    targetBucket<-'bay-breeding-np-nadit-635590664227'
    targetPath <- '/applications/R_SHINY/product_performance'
    
    
    savedObject <- paste0(app_dir,'/',fileName)
    targetObject <- paste0(targetPath,'/',fileName)
    h<-head_object(targetObject, bucket = targetBucket)
    
    
    last_modified <- unlist(list(attributes(h)[["last-modified"]]))
    
    timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
    
    if(file.exists(timestampfile)) {
        old_last_modified<-readLines(timestampfile)
    } else {
        old_last_modified<-''
    }
    
    if (! identical(last_modified,old_last_modified) ) {
       
        downloadedFile<-save_object(targetObject, bucket = targetBucket, file = savedObject)
        write(last_modified,file=timestampfile,ncolumns=1,append=FALSE,sep="")
    }
}