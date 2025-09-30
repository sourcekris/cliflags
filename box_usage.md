# Box CLI Usage for File Uploads

This document summarizes the key commands and flags used by the Box CLI for uploading files to Box.

## Primary Upload Command

The main command for uploading a single file is:
```sh
box files upload
```

---

## Key Arguments and Flags

`box files upload` uses a combination of positional arguments and flags to control uploads.

### Positional Arguments

*   **`<file_path>`**: The path to the local file to be uploaded.

### Important Flags

*   `--parent-id <folder_id>`: **(Value)** Specifies the ID of the folder where the file will be uploaded. `0` is the root folder.
*   `--name <new_name>`: **(Value)** Specifies a new name for the file in Box. If not provided, the original filename is used.

---

### Example Commands

**Upload a single file to the root folder:**
```sh
box files upload /path/to/local/file.txt --parent-id 0
```

**Upload a file to a specific folder with a new name:**
```sh
box files upload /path/to/local/file.txt --parent-id 12345 --name "new-filename.txt"
```
