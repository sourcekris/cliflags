### `az storage blob upload-batch`

### Global Flags

#### Value Flags

*   `--output` (string) 6, 7
*   `--query` (string) 6, 7
*   `--subscription` (string) 6, 7

#### Boolean Flags

*   `--debug` (boolean) 8, 6, 7
*   `--help` (boolean) 8, 6, 7
*   `--only-show-errors` (boolean) 8, 6, 7
*   `--verbose` (boolean) 8, 6, 7

### Specific Flags for `az storage blob upload-batch`

#### Value Flags

*   `--destination-container` (string) 9
*   `--source` (string) 9
*   `--destination-path` (string) 9
*   `--account-key` (string) 8
*   `--account-name` (string) 8, 9
*   `--auth-mode` (string) 8
*   `--connection-string` (string) 8
*   `--sas-token` (string) 8, 9
*   `--metadata` (string) 8
*   `--content-type` (string) 8

### `az storage blob copy start`

### Global Flags

#### Value Flags

*   `--output` (string) 6, 7
*   `--query` (string) 6, 7
*   `--subscription` (string) 6, 7

#### Boolean Flags

*   `--debug` (boolean) 8, 6, 7
*   `--help` (boolean) 8, 6, 7
*   `--only-show-errors` (boolean) 8, 6, 7
*   `--verbose` (boolean) 8, 6, 7

### Specific Flags for `az storage blob copy start`

#### Value Flags

*   `--destination-blob` or `-b` (string, required)
*   `--destination-container` or `-c` (string, required)
*   `--source-blob` (string)
*   `--account-key` (string)
*   `--account-name` (string)
*   `--auth-mode` (values: key, login)
*   `--blob-endpoint` (string)
*   `--connection-string` (string)
*   `--destination-blob-type` (values: AppendBlob, BlockBlob, Detect, PageBlob)
*   `--destination-if-match`
*   `--destination-if-modified-since`
*   `--destination-if-none-match`
*   `--destination-if-unmodified-since`
*   `--destination-lease-id`
*   `--destination-tags-condition`
*   `--metadata`
*   `--rehydrate-priority` or `-r`
*   `--requires-sync` (values: false, true)
*   `--sas-token`
*   `--source-account-key`
*   `--source-account-name`
*   `--source-blob`
*   `--source-container`
*   `--source-if-match`
*   `--source-if-modified-since`
*   `--source-if-none-match`
*   `--source-if-unmodified-since`
*   `--source-lease-id`
*   `--source-path`
*   `--source-sas`
*   `--source-share`
*   `--source-snapshot`
*   `--source-tags-condition`
*   `--source-uri` or `-u`
*   `--tags`
*   `--tier`
*   `--timeout`

#### Boolean Flags

### `az storage blob copy start-batch`

#### Value Flags

*   `--account-key` (string)
*   `--account-name` (string)
*   `--auth-mode` (values: key, login)
*   `--blob-endpoint` (string)
*   `--connection-string` (string)
*   `--destination-blob-type` (values: AppendBlob, BlockBlob, Detect, PageBlob)
*   `--destination-container` or `-c` (string, required)
*   `--destination-path`
*   `--pattern`
*   `--rehydrate-priority` or `-r`
*   `--sas-token`
*   `--source-account-key`
*   `--source-account-name`
*   `--source-container`
*   `--source-sas`
*   `--source-share`
*   `--source-uri` or `-u`
*   `--tier`

#### Boolean Flags

*   `--dryrun`