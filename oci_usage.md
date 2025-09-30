# OCI CLI Usage for Object Storage Uploads

This document summarizes the key commands and flags used by the Oracle Cloud Infrastructure (OCI) CLI for uploading files to OCI Object Storage.

## Primary Upload Command

The main command for uploading a single file is:
```sh
oci os object put
```

For uploading an entire directory recursively, the command is:
```sh
oci os object bulk-upload
```

---

## Key Flags for `oci os object put`

These flags are essential for defining the source of the local file and its destination in OCI Object Storage.

### Required Flags

*   `--bucket-name` (or `-bn`): Specifies the name of the target bucket where the object will be stored.
*   `--file`: The path to the local file to be uploaded. A value of `-` can be used to read the content from standard input (STDIN).

### Important Optional Flags

*   `--name`: Sets the name of the object as it will appear in the bucket. If this flag is omitted, the object name defaults to the filename of the source file.
*   `--namespace` (or `-ns`): The Object Storage namespace to use. If not provided, the CLI attempts to determine it automatically.
*   `--storage-tier`: Allows specifying a different storage tier for the object (e.g., `Archive`, `InfrequentAccess`) than the bucket's default.

### Example Command

A typical upload command looks like this:
```sh
oci os object put --bucket-name my-data-bucket --file ./local/path/archive.zip --name backups/archive-2025.zip
```

---

## Key Flags for `oci os object bulk-upload`

This command is designed for uploading the contents of a directory.

*   `--bucket-name` (or `-bn`): **(Required)** The name of the target bucket.
*   `--src-dir`: **(Required)** The path to the local directory whose contents will be uploaded.

### Example Command

```sh
oci os object bulk-upload --bucket-name my-website-assets --src-dir ./public/
```

---

## Identity and Authentication Flags

While not directly part of the upload logic, these global flags are used to specify credentials:

*   `--profile <name>`: Uses a specific profile from the OCI config file.
*   `--auth <type>`: Specifies the authentication mechanism (e.g., `api_key`, `instance_principal`).
*   `--config-file <path>`: Specifies a custom path to the OCI configuration file.
