# OpenStack Cinder CLI Usage for Volume Uploads

This document summarizes the key commands and flags used by the OpenStack Cinder CLI for uploading Cinder volumes to the Glance Image Service.

## Primary Upload Command

The main command for uploading a Cinder volume to the Glance Image Service is:
```sh
cinder upload-to-image
```

---

## Key Arguments and Flags

`cinder upload-to-image` uses a combination of positional arguments and flags to control the upload.

### Positional Arguments

*   **`<volume>`**: The name or ID of the Cinder volume to upload.
*   **`<image-name>`**: The name for the new image that will be created in Glance.

### Important Flags

*   `--force <True|False>`: **(Boolean)** Forces the upload of a volume even if it is in use.
*   `--disk-format <format>`: **(Value)** Specifies the disk format of the image (e.g., `raw`, `qcow2`).
*   `--container-format <format>`: **(Value)** Specifies the container format of the image (e.g., `bare`).

---

### Example Command

**Upload a Cinder volume to the Image service:**
```sh
cinder upload-to-image my-volume my-new-image --disk-format qcow2
```
