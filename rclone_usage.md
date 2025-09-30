# rclone CLI Usage for Copying Files

This document summarizes the key usage and flags for the `rclone` command-line tool, which is used for copying files and directories to and from various cloud storage providers.

## Primary Command

The main command for copying files and directories is:
```sh
rclone copy
```

---

## Key Arguments and Flags

`rclone` uses positional arguments to define the source and destination of the transfer.

### Positional Arguments

The basic structure for a transfer is:
```
rclone copy [options] [SOURCE] [DESTINATION]
```
- **`SOURCE`**: The source file or directory. This can be a local path or a remote path in the format `remote_name:path/to/source`.
- **`DESTINATION`**: The destination path. This can also be a local or remote path.

### Important Flags

*   `--dry-run`: **(Boolean)** Simulates the command without making any actual changes.
*   `-P` or `--progress`: **(Boolean)** Shows real-time progress during file transfers.
*   `--ignore-existing`: **(Boolean)** Skips all files that already exist on the destination.
*   `--checksum` or `-c`: **(Boolean)** Checks for changes using size and checksum.
*   `--include <pattern>`: **(Value)** Includes only files that match the specified pattern.
*   `--exclude <pattern>`: **(Value)** Excludes files that match the specified pattern.
*   `--log-file <file_path>`: **(Value)** Saves log output to a specified file.

---

### Example Commands

**Upload a local directory to a remote:**
```sh
rclone copy /local/path/to/directory remote_name:remote/path/
```

**Download a directory from a remote to the local machine:**
```sh
rclone copy remote_name:remote/path/to/directory /local/path/
```

**Copy files from one remote to another:**
```sh
rclone copy remote1:path/to/files remote2:path/to/destination
```
