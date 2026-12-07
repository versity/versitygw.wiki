See [S3 Userguide Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) for client workflow details.

This page is intended to described the server side implementation details for object versioning.

To enable versioning in versitygw, specify the directory to store all non-current object versions with the `--versioning-dir` option (or use VGW_VERSIONING_DIR environment variable).
***
```
   --versioning-dir value     the directory path to enable bucket versioning
```
To enable versioning, supply a top level directory separate from the posix gateway root directory with the `--versioning-dir` option. This will enable a shadow namespace to store non-current versions of objects.
***

## Example of versioning workflow and whats happening behind the scenes

### Starting the server
First we need to start the gateway with versioning support enabled. Do this by creating the directories and starting the gateway with the appropriate options:
```
mkdir -p /tmp/gw /tmp/versioning
versitygw -a sccesskey -s secretkey posix --versioning-dir /tmp/versioning /tmp/gw
```
For this case, `/tmp/gw` will host the primary object namespace, and /tmp/versioning will hold the non-current object versions. When the above is run, we get confirmation output that this did enable versioning:
```
Bucket versioning enabled with directory: /tmp/versioning
```

### Configuring the client
This example will use aws cli to drive the client side testing. The cli configuration is done with a few environment variables:
```
export AWS_ENDPOINT_URL=http://127.0.0.1:7070
export AWS_ACCESS_KEY_ID=accesskey
export AWS_SECRET_ACCESS_KEY=secretkey         
export AWS_REGION=us-east-1
```

### Testing object versions
First create a bucket:
```
% aws s3 mb s3://mybucket                  
make_bucket: mybucket
```
Then enable versioning on the bucket (even when versioning support is enabled in the gateway, the bucket versioning status must be specifically enabled for each bucket similar to AWS):
```
% aws s3api put-bucket-versioning --bucket mybucket --versioning-configuration Status=Enabled
```
At this point the directory corresponding to the bucket has been created in the primary object namespace, but nothing has been created in the versioning namespace:
```
# find /tmp/gw
/tmp/gw
/tmp/gw/mybucket

# find /tmp/versioning
/tmp/versioning
```
Now upload a new object:
```
 % aws s3 cp testfile s3://mybucket/testdir/testfile
upload: ./testfile to s3://mybucket/testdir/testfile
```
The primary namespace now shows the object, while the versioning namespace is still untouched:
```
# find /tmp/gw
/tmp/gw
/tmp/gw/mybucket
/tmp/gw/mybucket/.sgwtmp
/tmp/gw/mybucket/testdir
/tmp/gw/mybucket/testdir/testfile

# find /tmp/versioning
/tmp/versioning
```
The primary object does have a version ID though. This can be seen client side with:
```
% aws s3api list-object-versions --bucket mybucket --key testdir/testfile                                                 
{
    "IsTruncated": false,
    "KeyMarker": "testdir/testfile",
    "VersionIdMarker": "",
    "NextKeyMarker": "",
    "NextVersionIdMarker": "",
    "Versions": [
        {
            "ETag": "\"6e5537e94cf83e6eed27455f3f6bb911\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 5242880,
            "StorageClass": "STANDARD",
            "Key": "testdir/testfile",
            "VersionId": "01JTH094AY3DFMT42WRN4XH3P5",
            "IsLatest": true,
            "LastModified": "2025-05-05T19:55:30.525811+00:00"
        }
    ],
    "Name": "mybucket",
    "Prefix": "",
    "Delimiter": "",
    "MaxKeys": 1000,
    "EncodingType": ""
}
```
Or server side looking at the xattr:
```
# getfattr -d /tmp/gw/mybucket/testdir/testfile
getfattr: Removing leading '/' from absolute path names
# file: tmp/gw/mybucket/testdir/testfile
user.checksums="{\"Algorithm\":\"CRC64NVME\",\"Type\":\"FULL_OBJECT\",\"CRC32\":null,\"CRC32C\":null,\"SHA1\":null,\"SHA256\":null,\"CRC64NVME\":\"ZYKwli4qXiE=\"}"
user.etag="\"6e5537e94cf83e6eed27455f3f6bb911\""
user.version-id="01JTH094AY3DFMT42WRN4XH3P5"
```
Uploading the same object again will now move older versions into the versioning directory with the latest version always in the primary gateway directory.
```
% aws s3 cp testfile s3://mybucket/testdir/testfile                      
upload: ./testfile to s3://mybucket/testdir/testfile
```
And the resulting directory contents:
```
# find /tmp/gw
/tmp/gw
/tmp/gw/mybucket
/tmp/gw/mybucket/.sgwtmp
/tmp/gw/mybucket/testdir
/tmp/gw/mybucket/testdir/testfile

# find /tmp/versioning
/tmp/versioning
/tmp/versioning/mybucket
/tmp/versioning/mybucket/.sgwtmp
/tmp/versioning/mybucket/9b
/tmp/versioning/mybucket/9b/35
/tmp/versioning/mybucket/9b/35/88
/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22
/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22/01JTH094AY3DFMT42WRN4XH3P5
```
The path in the versioning directory comes from the sha256 has of the object name:
```
# echo -n "testdir/testfile" | sha256sum 
9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22  -
```
The bucket directory gets created at the top level, and the sub directories are created based on the leading 6 characters of the sha256 string. And finally the file itself is the version ID for that version of the object. So we can see that the pervious object version `01JTH094AY3DFMT42WRN4XH3P5` got moved to the `/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22` directory, and the file `/tmp/gw/mybucket/testdir/testfile` is now the latest version of the object.

This process will repeat for any further object uploads:
```
% aws s3 cp testfile s3://mybucket/testdir/testfile
upload: ./testfile to s3://mybucket/testdir/testfile
```
And now:
```
# find /tmp/gw
/tmp/gw
/tmp/gw/mybucket
/tmp/gw/mybucket/.sgwtmp
/tmp/gw/mybucket/testdir
/tmp/gw/mybucket/testdir/testfile

# find /tmp/versioning
/tmp/versioning
/tmp/versioning/mybucket
/tmp/versioning/mybucket/.sgwtmp
/tmp/versioning/mybucket/9b
/tmp/versioning/mybucket/9b/35
/tmp/versioning/mybucket/9b/35/88
/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22
/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22/01JTH094AY3DFMT42WRN4XH3P5
/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22/01JTH0TCYQ2PWXZTBV3RX04YYG
```

### Client workflow notes
Deleting object versions works the same as AWS, just specify the version ID:
```
% aws s3api delete-object --bucket mybucket --key testdir/testfile --version-id 01JTH094AY3DFMT42WRN4XH3P5
{
    "VersionId": "01JTH094AY3DFMT42WRN4XH3P5"
}
```
(from example above) The specified version is now removed:
```
# find /tmp/versioning
/tmp/versioning
/tmp/versioning/mybucket
/tmp/versioning/mybucket/.sgwtmp
/tmp/versioning/mybucket/9b
/tmp/versioning/mybucket/9b/35
/tmp/versioning/mybucket/9b/35/88
/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22
/tmp/versioning/mybucket/9b/35/88/9b35882f9ab28c3e7fe7e3fa2feee1c540f04de28c42b027d575f366491f7f22/01JTH0TCYQ2PWXZTBV3RX04YYG
```
Deleting a file object without specifying a version ID in a versioned
bucket publishes a delete marker at the object path. The previous version
is stored separately in the versioning directory:
```
% aws s3api delete-object --bucket mybucket --key testdir/testfile                                        
{
    "DeleteMarker": true,
    "VersionId": "01JTH226MNYJ22QDKRHC2TH0A8"
}
```
With xattr metadata, the current object path is normally a new zero-byte
file carrying only `delete-marker` and `version-id`, not a duplicate of
the previous version's contents:
```
# find /tmp/gw
/tmp/gw
/tmp/gw/mybucket
/tmp/gw/mybucket/.sgwtmp
/tmp/gw/mybucket/testdir
/tmp/gw/mybucket/testdir/testfile

# getfattr -d /tmp/gw/mybucket/testdir/testfile
getfattr: Removing leading '/' from absolute path names
# file: tmp/gw/mybucket/testdir/testfile
user.delete-marker=""
user.version-id="01JTH226MNYJ22QDKRHC2TH0A8"
```

Directory objects are marked in place. If a file cannot be replaced with
an empty marker in certain compatibility cases (for example, an open file
on Windows or a long filename that leaves no room for the temporary publish
name), the gateway marks the old file in place and retains its data.

All versions of all objects must be removed before a bucket can be deleted:
```
% aws s3api delete-bucket --bucket mybucket                 

An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty. You must delete all versions in the bucket.
```