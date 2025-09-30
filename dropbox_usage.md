# Dropbox CLI (dbxcli) Usage for File Uploads

This document summarizes the key commands and flags used by the Dropbox CLI (`dbxcli`) for uploading files to Dropbox.

## Primary Upload Command

The main command for uploading a single file is:
```sh
dbxcli put
```

---

## Key Arguments and Flags

`dbxcli put` uses positional arguments to define the source and destination of the transfer.

### Positional Arguments

The basic structure for a transfer is:
```
dbxcli put [options] [LOCAL_FILE] [REMOTE_PATH]
```
- **`LOCAL_FILE`**: The path to the local file to be uploaded.
- **`REMOTE_PATH`**: The destination path in your Dropbox. If omitted, the file is uploaded to the root of your Dropbox with its original name.

### Important Flags

*   `-v` or `--verbose`: **(Boolean)** Enables verbose logging, which can show upload progress.
*   `--as-member <member_id>`: **(Value)** Allows you to perform the action as a specific team member.

---

### Example Commands

**Upload a single file to the root of your Dropbox:**
```sh
dbxcli put /path/to/local/file.txt
```

**Upload a file to a specific folder in your Dropbox:**
```sh
dbxcli put /path/to/local/file.txt /Apps/MyApp/file.txt
```
