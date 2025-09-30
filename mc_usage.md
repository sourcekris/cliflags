# MinIO Client (mc) CLI Usage for Copying Files

This document summarizes the key usage and flags for the MinIO Client (`mc`) command-line tool, specifically for copying files and directories.

## Primary Command

The main command for copying files and directories is:
```sh
mc cp
```

---

## Key Arguments and Flags

`mc cp` uses positional arguments to define the source and destination of the transfer.

### Positional Arguments

The basic structure for a transfer is:
```
mc cp [options] [SOURCE] [DESTINATION]
```
- **`SOURCE`**: The source file or directory. This can be a local path or a remote path in the format `alias/bucket/object`.
- **`DESTINATION`**: The destination path. This can also be a local or remote path.

### Important Flags

*   `--recursive` or `-r`: **(Boolean)** Recursively copies entire directories.
*   `--attr <KEY=VALUE;>`: **(Value)** Adds custom metadata to the object.
*   `--checksum`: **(Boolean)** Adds a checksum to the uploaded object.
*   `--disable-multipart`: **(Boolean)** Disables multipart upload.
*   `--tags <KEY=VALUE&>`: **(Value)** Applies tags to the uploaded objects.
*   `--continue` or `-c`: **(Boolean)** Creates or resumes a copy session.

---

### Example Commands

**Upload a local file to a MinIO bucket:**
```sh
mc cp /local/path/to/file.txt myminio/my-bucket/remote-file.txt
```

**Download a directory recursively from a MinIO bucket to the local machine:**
```sh
mc cp --recursive myminio/my-bucket/remote-directory/ /local/path/
```

**Copy a file between two MinIO deployments:**
```sh
mc cp minio1/bucket1/file1.txt minio2/bucket2/file2.txt
```
