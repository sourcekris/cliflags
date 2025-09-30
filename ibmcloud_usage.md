# IBM Cloud CLI (ibmcloud) Usage for Object Storage Uploads

This document summarizes the key commands and flags used by the IBM Cloud CLI for uploading files to IBM Cloud Object Storage (COS).

## Primary Upload Command

The main command for uploading a single file to COS is:
```sh
ibmcloud cos object-put
```

---

## Key Flags for `ibmcloud cos object-put`

These flags are essential for defining the source of the local file and its destination in IBM Cloud Object Storage.

### Required Flags

*   `--bucket`: Specifies the name of the target bucket where the object will be stored.
*   `--key`: Sets the name (key) of the object as it will appear in the bucket.
*   `--body`: The path to the local file to be uploaded.

### Important Optional Flags

*   `--region`: Specifies the region where the bucket is located. If not provided, the default region is used.
*   `--output`: Sets the output format for the command's response (e.g., `json`).

### Example Command

A typical upload command looks like this:
```sh
ibmcloud cos object-put --bucket my-backup-bucket --key documents/archive-2025.zip --body ./local/path/archive.zip --region us-south
```
