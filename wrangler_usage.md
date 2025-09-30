# Cloudflare Wrangler CLI Usage for R2 Storage Uploads

This document summarizes the key commands and flags used by the Cloudflare Wrangler CLI for uploading files to R2 Storage.

## Primary Upload Command

The main command for uploading a single file to R2 is:
```sh
wrangler r2 object put
```

---

## Key Arguments and Flags for `wrangler r2 object put`

These arguments and flags are essential for defining the source of the local file and its destination in R2.

### Positional Arguments

*   **`OBJECT_PATH`**: **(Required)** The destination path for the object, in the format `{bucket_name}/{object_key}`. For example, `my-bucket/documents/report.pdf`.

### Required Flags

*   `--file <file_path>`: The path to the local file to be uploaded.

### Important Optional Flags

*   `--content-type <mime_type>`: Sets the `Content-Type` (MIME type) of the uploaded object.
*   `--cache-control <value>`: Sets the `Cache-Control` header for the object, controlling how it is cached by browsers and CDNs.
*   `--content-disposition <value>`: Sets the `Content-Disposition` header, which can suggest a filename for browsers when the user downloads the file.

### Example Command

A typical upload command looks like this:
```sh
wrangler r2 object put my-backup-bucket/archives/archive-2025.zip --file ./local/path/archive.zip --content-type "application/zip"
```
