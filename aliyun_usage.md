# Aliyun CLI Usage for Object Storage Service (OSS) Uploads

This document summarizes the key commands and flags used by the Aliyun CLI for uploading files to Alibaba Cloud Object Storage Service (OSS).

## Primary Upload Command

The main command for uploading files and directories to OSS is:
```sh
aliyun oss cp
```

---

## Key Flags and Arguments for Uploading

The `aliyun oss cp` command uses a combination of positional arguments and flags to control uploads.

### Positional Arguments

The basic structure for a transfer is:
```
aliyun oss cp [options] [SOURCE] [DESTINATION]
```
- **`SOURCE`**: The path to the local file or directory.
- **`DESTINATION`**: The remote OSS URI in the format `oss://<bucket_name>/<object_key>`.

### Important Flags

*   `-r` or `--recursive`: **(Boolean)** Enables recursive uploading of an entire directory.
*   `--include <pattern>`: **(Value)** Includes only files that match the specified pattern.
*   `--exclude <pattern>`: **(Value)** Excludes files that match the specified pattern.
*   `--acl <acl_type>`: **(Value)** Sets the Access Control List (ACL) for the uploaded object(s). Common values are `private`, `public-read`, and `public-read-write`.
*   `-f` or `--force`: **(Boolean)** Forces the upload to overwrite existing files without prompting for confirmation.
*   `-u` or `--update`: **(Boolean)** When uploading, this flag will only transfer files that are new or have been modified more recently than the corresponding file at the destination.
*   `--snapshot-path <path>`: **(Value)** Specifies a path to store snapshot information, which can be used to speed up incremental uploads.

---

### Example Commands

**Upload a single file:**
```sh
aliyun oss cp ./local/data.zip oss://my-data-bucket/backups/data.zip
```

**Upload a directory recursively, excluding temporary files:**
```sh
aliyun oss cp -r ./website/ oss://my-website-bucket/ --exclude "*.tmp"
```

**Upload only new or updated log files:**
```sh
aliyun oss cp -r --update /var/log/app/ oss://my-log-bucket/app-logs/
```
