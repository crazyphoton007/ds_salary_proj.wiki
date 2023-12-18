{
    "Version": "2012-10-17",
    "Id": "BucketFullAccessPolicy",
    "Statement": [
        {
            "Sid": "S3FullAccess",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::635590664227:role/bay-breeding-np-nadit-role"
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::bay-breeding-np-nadit-635590664227",
                "arn:aws:s3:::bay-breeding-np-nadit-635590664227/*"
            ]
        },
        {
            "Sid": "PublicReadForSpecificFile",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::bay-breeding-np-nadit-635590664227/specific-file.csv"
        }
    ]
}
