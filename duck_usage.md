# Duck CLI Usage
Reference: https://docs.duck.sh/cli/#uploads-with-upload

## Features
#### Downloads and uploads
* resume  Resume (Append existing files)
* overwrite  Overwrite (Overwrite all files)
* similar  Rename (Rename transferred files with a timestamp appended to the filename)
* rename  Rename existing (Rename existing files with timestamp appended to filename)
* skip  Skip (Skip transfer of files that already exist)
* compare  Compare (Skip files that match size, modification date or checksum)
* cancel  Cancel (Cancel)

#### Synchronize
* download  Download (Download changed and missing files)
* upload  Upload (Upload changed and missing files)
* mirror  Mirror (Download and Upload)
* cancel  Cancel (Cancel)

## Flags
    --anonymous                           No login
    --application <path>                  External editor application
 -c,--mkdir <url>                         Make directory
    --chmod <mode>                        Set explicit permission from octal mode value for uploaded file
    --copy <url> <url>                    Copy from origin server to target server
 -d,--download <url> <file>               Download file or folder. Denote a folder with a trailing '/'
 -D,--delete <url>                        Delete
    --debug                               Print debug output
 -e,--existing <action>                   Transfer actions for existing files
                                          Downloads and uploads:
                                          resume  Resume (Append existing files)
                                          overwrite  Overwrite (Overwrite all files)
                                          similar  Rename (Rename transferred files with a timestamp appended to the filename)
                                          rename  Rename existing (Rename existing files with timestamp appended to filename)
                                          skip  Skip (Skip transfer of files that already exist)
                                          compare  Compare (Skip files that match size, modification date or checksum)
                                          cancel  Cancel (Cancel)
                                          Synchronize:
                                          download  Download (Download changed and missing files)
                                          upload  Upload (Upload changed and missing files)
                                          mirror  Mirror (Download and Upload)
                                          cancel  Cancel (Cancel)
    --edit <url>                          Edit file in external editor
 -h,--help                                Print this help
 -i,--identity <private key file>         Selects a file from which the identity (private key) for public key authentication is read.
 -l,--list <url>                          List files in remote folder
 -L,--longlist <url>                      Long list format with modification date and permission mask
    --move <url> <file>                   Move or rename file on server
    --nochecksum                          Skip verifying checksum
    --nokeychain                          Do not save passwords in keychain
 -p,--password <password or secret key>   Password
 -P,--preserve                            Preserve permission, ACL, metadata and modification date
    --parallel <connections>              Number of concurrent connections to use for transfers
    --profile <profile>                   Use connection profile
    --purge <url>                         Invalidate file in CDN
 -q,--quiet                               Suppress progress messages
 -r,--retry <count>                       Retry failed connection attempts
    --region <location>                   Location of bucket or container
    --synchronize <url> <directory>       Synchronize folders
    --throttle <bytes per second>         Throttle bandwidth
 -u,--username <username or access key>   Username
    --udt                                 Use UDT protocol if applicable
    --upload <url> <file>                 Upload file or folder recursively
 -V,--version                             Show version number and quit.
 -v,--verbose                             Print transcript
    --vault <path>                        Unlock vault
 -y,--assumeyes                           Assume yes for all prompts

### Protocols Supported with URI Format
| Protocol             | URI Format(s)                                                                        |
| :------------------- | :----------------------------------------------------------------------------------- |
| FTP                  | `ftp://<hostname>/<path>`                                                            |
| FTPS                 | `ftps://<hostname>/<path>`                                                           |
| SFTP                 | `sftp://<hostname>/<path>`                                                           |
| WebDAV (HTTP)        | `dav://<hostname>/<path>`                                                            |
| WebDAV (HTTPS)       | `davs://<hostname>/<path>`                                                           |
| SMB                  | `smb://<hostname>/<path>`                                                            |
| Local Disk           | `file:/<path>`, `file:<path>`                                                        |
| Nextcloud            | `nextcloud://<hostname>/<path>`                                                      |
| ownCloud             | `owncloud://<hostname>/<path>`                                                       |
| Amazon S3            | `s3://<hostname>/<container>/<key>`, `s3:/<container>/<key>`, `s3:<container>/<key>` |
| Google Storage       | `gs:/<path>`, `gs:<path>`                                                            |
| OpenStack Swift      | `swift://<hostname>/<container>/<key>`                                               |
| Azure Blob Storage   | `azure:/<container>/<key>`, `azure:<container>/<key>`                                |
| Backblaze B2         | `b2:/<container>/<key>`, `b2:<container>/<key>`                                      |
| Microsoft OneDrive   | `onedrive:/<path>`, `onedrive:<path>`                                                |
| Microsoft Sharepoint | `sharepoint:/<path>`, `sharepoint:<path>`                                            |
| Dropbox              | `dropbox:/<path>`, `dropbox:<path>`                                                  |
| Google Drive         | `googledrive:/<path>`, `googledrive:<path>`                                          |
| Box                  | `box:/<path>`, `box:<path>`                                                          |
| DRACOON              | `dracoon://<hostname>/<path>`                                                        |
| Spectra S3 (HTTPS)   | `spectra://<hostname>/<container>/<key>`                                             | 
| Rackspace Cloud      | `rackspace:/<container>/<key>`, `rackspace:<container>/<key>`                        |

