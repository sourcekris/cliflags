### Global Flags

#### Value Flags
*   `--endpoint-url` (string)
*   `--output` (string)
*   `--query` (string)
*   `--profile` (string)
*   `--region` (string)
*   `--ca-bundle` (string)
*   `--cli-read-timeout` (int)
*   `--cli-connect-timeout` (int)
*   `--cli-binary-format` (string)
*   `--version` (string)
*   `--color` (string)
*   `--cli-input-json` (string)
*   `--cli-input-yaml` (string)
*   `--generate-cli-skeleton` (string)
*   `--expected-bucket-owner` (string)

#### Boolean Flags
*   `--debug` (boolean)
*   `--no-verify-ssl` (boolean)
*   `--no-paginate` (boolean)
*   `--no-sign-request` (boolean)
*   `--no-cli-pager` (boolean)
*   `--cli-auto-prompt` (boolean)
*   `--no-cli-auto-prompt` (boolean)

### aws s3 cp

#### Positional Arguments
*   `<source>` (string)
*   `<destination>` (string)

#### Value Flags
*   `--include` (string)
*   `--exclude` (string)
*   `--storage-class` (string)
*   `--acl` (string)
*   `--sse` (string)
*   `--sse-kms-key-id` (string)
*   `--sse-c` (string)
*   `--sse-c-key` (blob)
*   `--sse-c-copy-source` (string)
*   `--sse-c-copy-source-key` (blob)
*   `--grants` (string)
*   `--website-redirect` (string)
*   `--content-type` (string)
*   `--cache-control` (string)
*   `--content-disposition` (string)
*   `--content-encoding` (string)
*   `--content-language` (string)
*   `--expires` (string)
*   `--source-region` (string)
*   `--progress-frequency` (integer)
*   `--request-payer` (string)
*   `--checksum-mode` (string)
*   `--checksum-algorithm` (string)
*   `--metadata` (map)
*   `--copy-props` (string)
*   `--metadata-directive` (string)
*   `--expected-size` (string)
*   `--page-size` (integer)
*   `--request-payer` (string)

#### Boolean Flags
*   `--recursive` (boolean)
*   `--quiet` (boolean)
*   `--dryrun` (boolean)
*   `--follow-symlinks` / `--no-follow-symlinks` (boolean)
*   `--no-guess-mime-type` (boolean)
*   `--only-show-errors` (boolean)
*   `--no-progress` (boolean)
*   `--progress-multiline` (boolean)
*   `--ignore-glacier-warnings` (boolean)
*   `--force-glacier-transfer` (boolean)

### aws s3 sync

#### Positional Arguments
*   `<source>` (string)
*   `<destination>` (string)

#### Value Flags
*   `--include` (string)
*   `--exclude` (string)
*   `--acl` (string)
*   `--sse` (string)
*   `--sse-c` (string)
*   `--sse-c-key` (blob)
*   `--sse-kms-key-id` (string)
*   `--sse-c-copy-source` (string)
*   `--sse-c-copy-source-key` (blob)
*   `--storage-class` (string)
*   `--grants` (string)
*   `--website-redirect` (string)
*   `--content-type` (string)
*   `--cache-control` (string)
*   `--content-disposition` (string)
*   `--content-encoding` (string)
*   `--content-language` (string)
*   `--expires` (string)
*   `--source-region` (string)
*   `--progress-frequency` (integer)
*   `--page-size` (integer)
*   `--request-payer` (string)
*   `--checksum-mode` (string)
*   `--checksum-algorithm` (string)
*   `--metadata` (map)
*   `--copy-props` (string)
*   `--metadata-directive` (string)
*   `--checksum-mode` (string)
*   `--checksum-algorithm` (string)
*   `--request-payer` (string)

#### Boolean Flags
*   `--dryrun` (boolean)
*   `--quiet` (boolean)
*   `--follow-symlinks` / `--no-follow-symlinks` (boolean)
*   `--no-guess-mime-type` (boolean)
*   `--only-show-errors` (boolean)
*   `--no-progress` (boolean)
*   `--progress-multiline` (boolean)
*   `--ignore-glacier-warnings` (boolean)
*   `--force-glacier-transfer` (boolean)
*   `--size-only` (boolean)
*   `--exact-timestamps` (boolean)
*   `--delete` (boolean)

### aws s3api put-object

#### Positional Arguments
*   None.

#### Value Flags
*   `--bucket` (string)
*   `--key` (string)
*   `--body` (blob)
*   `--acl` (string)
*   `--cache-control` (string)
*   `--content-disposition` (string)
*   `--content-encoding` (string)
*   `--content-language` (string)
*   `--content-length` (long)
*   `--content-md5` (string)
*   `--content-type` (string)
*   `--expires` (timestamp)
*   `--grant-full-control` (string)
*   `--grant-read` (string)
*   `--grant-read-acp` (string)
*   `--grant-write-acp` (string)
*   `--metadata` (map)
*   `--server-side-encryption` (string)
*   `--storage-class` (string)
*   `--website-redirect-location` (string)
*   `--sse-customer-algorithm` (string)
*   `--sse-customer-key` (string)
*   `--sse-customer-key-md5` (string)
*   `--ssekms-key-id` (string)
*   `--ssekms-encryption-context` (string)
*   `--request-payer` (string)
*   `--tagging` (string)
*   `--object-lock-mode` (string)
*   `--object-lock-retain-until-date` (timestamp)
*   `--object-lock-legal-hold-status` (string)
*   `--checksum-algorithm` (string)
*   `--checksum-type` (string)

#### Boolean Flags
*   `--cli-auto-prompt` (boolean)

### aws s3api create-multipart-upload

#### Positional Arguments
*   None.

#### Value Flags
*   `--bucket` (string)
*   `--key` (string)
*   `--acl` (string)
*   `--cache-control` (string)
*   `--content-disposition` (string)
*   `--content-encoding` (string)
*   `--content-language` (string)
*   `--content-type` (string)
*   `--expires` (timestamp)
*   `--grant-full-control` (string)
*   `--grant-read` (string)
*   `--grant-read-acp` (string)
*   `--grant-write-acp` (string)
*   `--metadata` (map)
*   `--server-side-encryption` (string)
*   `--server-side-encryption-aws-kms-key-id` (string)
*   `--server-side-encryption-context` (string)
*   `--server-side-encryption-customer-algorithm` (string)
*   `--server-side-encryption-customer-key` (string)
*   `--server-side-encryption-customer-key-md5` (string)
*   `--website-redirect-location` (string)
*   `--request-payer` (string)
*   `--tagging` (string)
*   `--object-lock-mode` (string)
*   `--object-lock-retain-until-date` (timestamp)
*   `--object-lock-legal-hold-status` (string)
*   `--checksum-algorithm` (string)
*   `--checksum-type` (string)

#### Boolean Flags
*   None.

### aws s3api upload-part

#### Positional Arguments
*   None.

#### Value Flags
*   `--bucket` (string)
*   `--key` (string)
*   `--part-number` (integer)
*   `--upload-id` (string)
*   `--body` (streaming blob)
*   `--content-length` (long)
*   `--content-md5` (string)
*   `--checksum-algorithm` (string)
*   `--checksum-crc32` (string)
*   `--checksum-crc32-c` (string)
*   `--checksum-crc64-nvme` (string)
*   `--checksum-sha1` (string)
*   `--checksum-sha256` (string)
*   `--sse-customer-algorithm` (string)
*   `--sse-customer-key` (string)
*   `--sse-customer-key-md5` (string)
*   `--request-payer` (string)
*   `--checksum-type` (string)

#### Boolean Flags
*   None.

### aws s3api complete-multipart-upload

#### Positional Arguments
*   None.

#### Value Flags
*   `--bucket` (string)
*   `--key` (string)
*   `--upload-id` (string)
*   `--multipart-upload` (structure)
*   `--checksum-crc32` (string)
*   `--checksum-crc32-c` (string)
*   `--checksum-sha1` (string)
*   `--checksum-sha256` (string)
*   `--request-payer` (string)
*   `--sse-customer-algorithm` (string)
*   `--sse-customer-key` (string)
*   `--sse-customer-key-md5` (string)
*   `--checksum-type` (string)

#### Boolean Flags
*   None.

### aws fsx copy-backup

#### Positional Arguments
*   None.

#### Value Flags
*   `--client-request-token` (string)
*   `--source-backup-id` (string)
*   `--source-region` (string)
*   `--kms-key-id` (string)
*   `--tags` (list)

#### Boolean Flags
*   `--copy-tags` / `--no-copy-tags` (boolean)