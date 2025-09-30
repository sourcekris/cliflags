# megaput CLI Usage for File Uploads

This document summarizes the key commands and flags used by the `megaput` (part of the `megatools` suite) for uploading files to Mega.nz.

## Primary Upload Command

The command for uploading one or more files is:
```sh
megaput
```

---

## Key Flags and Arguments for Uploading

`megaput` uses a combination of flags and positional arguments to control uploads.

### Required Flags

*   `--path <remote_path>`: Specifies the remote directory on your Mega.nz account where the files will be uploaded.

### Positional Arguments

*   **`<local_paths>`**: One or more paths to the local files that you want to upload.

### Important Optional Flags

*   `--username <email>` or `-u <email>`: Your Mega.nz account username.
*   `--password <password>` or `-p <password>`: Your Mega.nz account password.
*   `--no-progress`: Disables the upload progress bar.
*   `--config <path>`: Specifies a custom path to the configuration file.

---

### Example Command

**Upload a single file:**
```sh
megaput --path /Root/Documents/ "report.pdf"
```

**Upload multiple files to a specific folder:**
```sh
megaput --path /Root/Images/ --username myuser@example.com "photo1.jpg" "photo2.png"
```
