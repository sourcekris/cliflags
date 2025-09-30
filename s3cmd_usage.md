# s3cmd CLI Usage for Object Storage Uploads

This document summarizes the key commands and flags used by the `s3cmd` CLI for uploading files to S3-compatible object storage.

## Primary Upload Commands

*   `s3cmd put`: Uploads a single file. When used with the `--recursive` flag, it can upload an entire directory.
*   `s3cmd sync`: Synchronizes a local directory to a remote S3 bucket, only transferring new or modified files.

---

## Key Flags and Arguments for Uploading

`s3cmd` uses a combination of positional arguments and flags to control uploads.

### Positional Arguments

The basic structure for a transfer is:
```
s3cmd [command] [options] [SOURCE] [DESTINATION]
```
- **`SOURCE`**: The path to the local file or directory.
- **`DESTINATION`**: The remote S3 URI in the format `s3://<bucket_name>/<object_key>`.

### Important Flags

*   `-r` or `--recursive`: **(Boolean)** Enables directory uploads when used with the `put` command.
*   `-P` or `--acl-public`: **(Boolean)** Makes the uploaded object(s) publicly readable.
*   `-e` or `--encrypt`: **(Boolean)** Enables server-side encryption for the uploaded object(s).
*   `--skip-existing`: **(Boolean)** When used with `sync`, this flag prevents `s3cmd` from re-uploading files that already exist at the destination.
*   `--delete-removed`: **(Boolean)** When used with `sync`, this flag will delete any files in the destination that are not present in the source directory.
*   `-n` or `--dry-run`: **(Boolean)** Simulates the command without performing any actual transfers, showing what would be done.
*   `-c <file>` or `--config=<file>`: **(Value)** Specifies a different configuration file to use instead of the default `~/.s3cfg`.

---

### Example Commands

**Upload a single file:**
```sh
s3cmd put ./local/path/document.pdf s3://my-company-bucket/documents/document.pdf
```

**Upload a directory recursively:**
```sh
s3cmd put --recursive ./local/images/ s3://my-company-bucket/images/
```

**Synchronize a local directory to S3, deleting remote files that don't exist locally:**
```sh
s3cmd sync --delete-removed ./website/ s3://my-website-bucket/
```
