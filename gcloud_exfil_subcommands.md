# gcloud storage cp
---
### Positional Arguments
*   **OBJECT_LOCATION**: The local file path of the object you want to upload, such as `Desktop/dog.png`.[1]
*   **gs://DESTINATION_BUCKET_NAME**: The name of the target bucket where the object will be uploaded.[1]

### Boolean Flags
*   **--recursive** or **-r**: Recursively copies an entire directory tree, including all files and subdirectories, to the destination bucket.[6]
*   **--read-paths-from-stdin** or **-I**: Reads the list of resources to copy from standard input (stdin) instead of command-line arguments.[6]
*   **--all-versions** or **-A**: Copies all source versions from a source bucket or folder. This is only useful when the destination bucket has Object Versioning enabled.[6]
*   **--no-clobber** or **-n**: Prevents overwriting existing files or objects at the destination.[6]
*   **--continue-on-error** or **-c**: Continues the command execution even if some operations fail. The command will exit with a non-zero status if any operations were unsuccessful.[6]
*   **--daisy-chain** or **-D**: Forces an object copy by downloading it locally and then re-uploading it, which can change a composite object into a non-composite one.[6]
*   **--do-not-decompress**: Prevents the automatic decompression of downloaded gzip files.[6]
*   **--include-managed-folders**: Includes managed folders in the command operation.[6]
*   **--print-created-message** or **-v**: Prints the version-specific URL for each copied object.[6]
*   **--skip-unsupported** or **-U**: Skips objects with unsupported object types during the transfer.[6]
*   **--preserve-acl** or **--no-preserve-acl** or **-p**: Preserves ACLs when performing a copy in the cloud. This requires `OWNER` access to all copied objects.[6]
*   **--gzip-in-flight-all** or **-J**: Applies gzip transport encoding to all uploaded files, regardless of their extension.[6]

### Value Flags
*   **--exclude**: Specifies a regex pattern for files to ignore during transfer.[2]
*   **--include**: Specifies a regex pattern for files to include.[2]
*   **--additional-headers**=`HEADER`=`VALUE`: Allows you to include arbitrary key-value headers in storage API calls.[6]
*   **--content-md5**=`MD5_DIGEST`: Manually specifies an MD5 hash for the content of a single file being uploaded for validation.[6]
*   **--storage-class**=`STORAGE_CLASS` or **-s** `STORAGE_CLASS`: Specifies the storage class of the destination object.[6]
*   **--canned-acl**=`PREDEFINED_ACL` or **--predefined-acl**=`PREDEFINED_ACL` or **-a** `PREDEFINED_ACL`: Applies a predefined ACL to a resource.[6]
*   **--gzip-in-flight**= or **-j**: Applies gzip transport encoding to uploads that match the specified file extensions.[6]
*   **--gzip-local**= or **-z**: Applies gzip content encoding to uploads that match the specified file extensions, compressing the data before it is uploaded.[6]

# gcloud storage rsync
---
### Positional Arguments
*   **SOURCE**: The source directory to be synchronized. This can be a local directory or a GCS bucket.[3]
*   **DESTINATION**: The destination where the data will be synchronized. This can be a local directory or a GCS bucket.[3]

### Boolean Flags
*   **--delete-unmatched-destination-objects**: Deletes files at the destination that do not have a corresponding file at the source.[3]
*   **--dry-run**: Simulates the synchronization process without making any changes, showing what operations would be performed.[3]
*   **--checksums-only**: Compares object hashes rather than modification times to determine if files have changed.[3]
*   **--no-clobber**: Prevents existing files at the destination from being overwritten.[3]
*   **--continue-on-error**: Continues the operation even if some transfers fail.[3]

### Value Flags
*   **--exclude**: Specifies a regex pattern for files to skip during the synchronization.[3]
*   **--additional-headers**: Allows including arbitrary headers in storage API calls.[3]
*   **--canned-acl**: Applies a predefined ACL (Access Control List) to the transferred resources.[3]
*   **--gzip-in-flight**: Applies gzip transport encoding to file uploads based on their extensions.[3]
*   **--gzip-in-flight-all**: Applies gzip transport encoding to all file uploads.[3]

# gcloud alpha transfer jobs create
---
### Positional Arguments
*   **SOURCE**: The source of the data to be transferred. This can be a variety of locations including a Google Cloud Storage bucket, Amazon S3, Azure Blob Storage, a POSIX filesystem, Hadoop Distributed File System (HDFS), or a TSV file containing a list of publicly accessible URLs.[4]
*   **DESTINATION**: The destination for the data transfer, which can be a Google Cloud Storage bucket or a POSIX filesystem.[4]

### Value Flags
*   **--name=NAME**: A unique, user-defined name for the transfer job.[4]
*   **--source-creds-file**: Specifies the credentials file for the source, particularly for external cloud providers like Amazon S3.[4]
*   **--schedule-repeats-every**: Sets the job to repeat at a specified time interval, such as `1d` for a daily transfer.[4]
*   **--include-prefixes**: Filters the transfer to only include objects that have the specified prefixes.[4]
*   **--include-modified-after-relative**: Filters the transfer to include only objects that have been modified within a specified time frame relative to the start of the job.[4]
*   **--source-agent-pool**: Specifies the file transfer agent pool to use for transfers from a POSIX filesystem.[4]

# gsutil cp
---
### Positional Arguments
*   **SOURCE**: The local file path to the object(s) you want to upload, which can include wildcards like `*.txt`.[2]
*   **DESTINATION**: The target Google Cloud Storage bucket, which is prefixed with `gs://` (e.g., `gs://my_bucket`).[2]

### Boolean Flags
*   **-R** or **-r**: Recursively copies an entire directory tree to the destination bucket, preserving the source directory structure.[2]
*   **-I**: Allows the command to read a list of URLs (one per line) from standard input instead of command-line arguments.[2]

# gsutil rsync
---
### Positional Arguments
*   **SOURCE**: The source directory to be synchronized. This can be a local directory or a GCS bucket.[5]
*   **DESTINATION**: The destination where the data will be synchronized. This can be a local directory or a GCS bucket.[5]

# Global Flags
---
### Boolean Flags
*   **-m**: A global flag that enables parallel (multi-threaded/multi-processing) operations for commands like `cp` and `rsync`. This flag is required to achieve parallel processing with `gsutil`, whereas `gcloud storage` commands perform this by default.[5, 2]