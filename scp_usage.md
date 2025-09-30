# scp (Secure Copy) CLI Usage

This document summarizes the key usage and flags for the `scp` command-line tool, which is used for securely copying files between hosts on a network.

## Primary Command

The command for secure copy operations is:
```sh
scp
```

---

## Key Arguments and Flags

`scp` uses positional arguments to define the source and destination of the transfer.

### Positional Arguments

The basic structure for a transfer is:
```
scp [options] [user@]source_host:/path/to/source [user@]dest_host:/path/to/destination
```
- **`[user@]source_host:/path/to/source`**: The source file or directory. This can be a local path or a remote path.
- **`[user@]dest_host:/path/to/destination`**: The destination path. This can also be a local or remote path.

### Important Flags

*   `-r`: **(Boolean)** Recursively copy entire directories.
*   `-P <port>`: **(Value)** Specifies the port to connect to on the remote host. Note that this is an uppercase "P".
*   `-i <identity_file>`: **(Value)** Specifies a file from which the identity (private key) for public key authentication is read.
*   `-q`: **(Boolean)** Quiet mode. This suppresses the progress meter and non-error messages.
*   `-C`: **(Boolean)** Enables compression, which can speed up the transfer over slower networks.
*   `-v`: **(Boolean)** Verbose mode. Prints debugging messages, which is useful for troubleshooting connection or authentication issues.

---

### Example Commands

**Upload a single file to a remote server:**
```sh
scp /path/to/local/file.txt user@remote.example.com:/home/user/documents/
```

**Download a single file from a remote server:**
```sh
scp user@remote.example.com:/var/log/syslog.log /tmp/
```

**Upload a directory recursively using a specific port and identity file:**
```sh
scp -r -P 2222 -i ~/.ssh/id_rsa_personal ./local_project/ user@staging.server.com:/var/www/html/
```
