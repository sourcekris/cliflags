### `azcopy copy`

### Global Flags

#### Value Flags

*   `--log-level` (string) [1]
*   `--output-type` (string) [1]

#### Boolean Flags

*   `--dry-run` (boolean) [1]

### Specific Flags for `azcopy copy`

#### Positional Arguments

*   `<source>` (string) [2, 3]
*   `<destination>` (string) [2, 3]

#### Value Flags

*   `--blob-tags` (string) [2, 4]
*   `--blob-type` (string) [2]
*   `--block-blob-tier` (string) [2]
*   `--exclude-pattern` (string) [2, 1]
*   `--exclude-path` (string) [2, 1]
*   `--include-after` (string) [2]
*   `--include-before` (string) [2]
*   `--include-pattern` (string) [2, 1]
*   `--include-path` (string) [2, 1]
*   `--s2s-preserve-access-tier` (string) [4]

#### Boolean Flags

*   `--overwrite` (boolean) [1]
*   `--preserve-info` (boolean) [5]
*   `--preserve-permissions` (boolean) [5]
*   `--put-md5` (boolean) [5, 1]
*   `--recursive` (boolean) [2, 1]