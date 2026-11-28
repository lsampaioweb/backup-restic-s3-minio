# Restic Backup to Local or MinIO Storage

This project provides Bash scripts for creating, maintaining, checking, restoring, and copying Restic repositories on macOS and Ubuntu.

The scripts support two repository backends:

- `local`: a filesystem path such as `/media/luciano.souza/Luciano/Backup`
- `minio`: an S3-compatible URL such as `s3:https://minio.example.test/my-bucket`

The operating system is detected from `uname -s`. macOS (`Darwin`) and Linux (`Linux`, configured as Ubuntu) are supported.

## How It Works

The main workflow is:

1. `init.sh` initializes a repository once.
2. `backup.sh` creates a snapshot from an include file and an exclude file.
3. `forget.sh` applies the configured retention policy.
4. `prune.sh` removes unneeded repository data.
5. `check.sh` checks repository integrity.

`restic-backup.sh` runs steps 2 through 5 in that order. The scripts use `set -e`, so a failed step stops the workflow.

## Prerequisites

Install the following on the machine that runs the scripts:

- [Restic](https://restic.net/)
- Bash
- `security` and macOS Keychain on macOS
- `secret-tool` and a working Libsecret/DBus session on Ubuntu
- `mc` is useful for managing MinIO, but the backup scripts call Restic directly and do not require `mc`

Example installation commands:

```bash
# macOS
brew install restic

# Ubuntu
sudo apt install -y restic libsecret-tools
```

Make every top-level script executable:

```bash
chmod u+x *.sh
```

## Configuration

Common settings are in `variables/main.sh`:

- `GOMAXPROCS=1` limits Go runtime parallelism. It is not a Restic-specific CPU setting.
- Retention defaults to 24 monthly, 4 weekly, 30 daily, and 24 hourly snapshots. A repository-specific `retention.sh` can override these values. The Ubuntu `LSampaio` profile currently keeps 6 monthly, 4 weekly, 7 daily, and 8 hourly snapshots; the `fast` profile keeps the defaults.
- The repository type is the first argument: `local` or `minio`.

The OS-specific files are selected automatically:

| Platform | Local repository | MinIO repository |
| --- | --- | --- |
| macOS | `variables/macos-local.sh` | `variables/macos-minio.sh` |
| Ubuntu/Linux | `variables/ubuntu-local.sh` | `variables/ubuntu-minio.sh` |

The macOS configuration currently expects Restic at `/usr/local/bin/restic`. The Ubuntu configuration resolves Restic with `which restic`. Adjust those files if Restic is installed elsewhere.

Do not put repository passwords or MinIO credentials in this README or in tracked files. The scripts read them at runtime through `passwordCommand`. MinIO profiles also set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

## Credentials

The credential names must match the commands in the selected variables file.

### macOS Keychain

```bash
# Repository password
security add-generic-password -a "$USER" -U -s "restic_backup_local" -j "restic_backup_local" -w

# MinIO repository password
security add-generic-password -a "$USER" -U -s "restic-backup-password" -j "restic-backup-password" -w

# MinIO access key
security add-generic-password -a "$USER" -U -s "restic-backup-access-key-id" -j "restic-backup-access-key-id" -w

# MinIO secret key
security add-generic-password -a "$USER" -U -s "restic-backup-secret-access-key" -j "restic-backup-secret-access-key" -w
```

### Ubuntu Libsecret

```bash
# Repository password
secret-tool store --label="restic_backup_local" secret restic_backup_local

# MinIO repository password
secret-tool store --label="restic-backup-password" secret restic-backup-password

# MinIO access key
secret-tool store --label="restic-backup-access-key-id" secret restic-backup-access-key-id

# MinIO secret key
secret-tool store --label="restic-backup-secret-access-key" secret restic-backup-secret-access-key
```

Ubuntu scheduled jobs need access to the same DBus session and keyring as the interactive user. Verify credential lookup manually before using cron; a cron process may not have the required session environment.

## Include and Exclude Files

`backup.sh` always passes one `--files-from` file and one `--exclude-file` file to Restic.

The default files are:

```text
files/macos/includes.txt
files/macos/excludes.txt
files/ubuntu/includes.txt
files/ubuntu/excludes.txt
```

These files contain absolute paths and must be reviewed for each host. The checked-in examples contain paths for specific users and machines; they are not portable defaults.

The Ubuntu default exclude file omits editor backup files, object and bytecode files, ISO and DEB packages, Windows executables and libraries (`*.exe`, `*.dll`), Java archives (`*.jar`), ZIP archives, Java heap dumps (`*.hprof`), caches, trash, temporary directories, runtime directories, and selected log files. Review these exclusions before relying on them; Restic will not back up excluded files.

To use a machine-specific profile, provide a machine name or let the script use `hostname -s`:

```text
files/<os>/<machine-name>/includes.txt
files/<os>/<machine-name>/excludes.txt
```

The machine profile is used only when both files exist. Otherwise, the default OS pair is used. The existing Ubuntu `mini-pc-01` profile is an example.

Retention profiles are selected independently from machine profiles. For local repositories, the parent directory name selects the profile. For MinIO repositories, the bucket name selects the profile:

```text
files/ubuntu/LSampaio/retention.sh  <- /media/luciano.souza/LSampaio/Backup
files/ubuntu/fast/retention.sh      <- /media/luciano.souza/fast/Backup
files/ubuntu/<bucket>/retention.sh  <- s3:https://minio.example.test/<bucket>
```

The repository profile is derived from the command's repository argument; no repository paths or bucket names are hard-coded in the scripts. If no matching `retention.sh` exists, the default retention values are used.

Backups receive a monthly tag based on `date +%B`, such as `January` or `November`.

## Command Syntax

For most commands:

```bash
./<script>.sh <local|minio> <repository> [machine-name]
```

Use quotes around repository paths or URLs containing shell-special characters. The current scripts do not safely support repository paths containing spaces.

### Initialize

Run once for each repository:

```bash
./init.sh local "/path/to/restic-repository" [machine-name]
./init.sh minio "s3:https://minio.example.test/bucket" [machine-name]
```

### Backup and full routine

```bash
./backup.sh local <repository> [machine-name]
./restic-backup.sh local <repository> [machine-name]

./backup.sh minio <repository> [machine-name]
./restic-backup.sh minio <repository> [machine-name]
```

### Repository maintenance

```bash
./check.sh <local|minio> <repository> [machine-name]
./snapshots.sh <local|minio> <repository> [machine-name]
./forget.sh <local|minio> <repository> [machine-name]
./prune.sh <local|minio> <repository> [machine-name]
./unlock.sh <local|minio> <repository> [machine-name]
```

`forget.sh` removes snapshot references according to the retention policy. `prune.sh` is a separate operation that reclaims unused data.

### Restore

```bash
./restore.sh <local|minio> <repository> [machine-name] [snapshot-id] [target]
```

Defaults are snapshot `latest` and target `/tmp/$USER/backup`:

```bash
./restore.sh local <repository>
./restore.sh local <repository> my-host latest /tmp/restore
```

Because the arguments are positional, provide a machine-name placeholder when supplying a snapshot ID or target.

### Copy snapshots

The destination repository is the second argument and the source repository is the fourth:

```bash
./copy.sh <local|minio> <destination-repository> [machine-name] <source-repository>
```

For example:

```bash
./copy.sh local /media/backups/destination my-host /media/backups/source
```

The selected profile's password and MinIO credentials must be able to access both repositories.

## macOS launchd

The checked-in plists contain hard-coded paths under `/Users/lsampaio/Luciano/...`. Edit the script, repository, and log paths before installing them. Create the referenced log directory first.

The two local jobs run on staggered four-hour schedules. The MinIO job has `RunAtLoad`, a 3600-second interval, and a calendar trigger at minute 15. These are not all equivalent to “every hour”.

Install and load the jobs:

```bash
mkdir -p ~/Library/LaunchAgents /Users/lsampaio/Luciano/logs
cp MacOS/restic-backup-local-02.plist ~/Library/LaunchAgents/
cp MacOS/restic-backup-local-03.plist ~/Library/LaunchAgents/
cp MacOS/restic-backup-minio-01.plist ~/Library/LaunchAgents/

launchctl load ~/Library/LaunchAgents/restic-backup-local-02.plist
launchctl load ~/Library/LaunchAgents/restic-backup-local-03.plist
launchctl load ~/Library/LaunchAgents/restic-backup-minio-01.plist
```

The MinIO plist label is `restic-backup-minio`, not `restic-backup-minio-01`. Inspect labels with:

```bash
launchctl list | grep restic-backup
```

Stop and unload using the labels and plist paths from the installed files:

```bash
launchctl stop restic-backup-local-02
launchctl stop restic-backup-local-03
launchctl stop restic-backup-minio

launchctl unload ~/Library/LaunchAgents/restic-backup-local-02.plist
launchctl unload ~/Library/LaunchAgents/restic-backup-local-03.plist
launchctl unload ~/Library/LaunchAgents/restic-backup-minio-01.plist
```

## Ubuntu cron

Edit the user's crontab:

```bash
crontab -e
```

Use real paths and repository values, not angle-bracket placeholders:

```cron
# Example: run the full routine at the start of every hour.
0 * * * * /absolute/path/to/restic-backup.sh local /absolute/path/to/repository >> /absolute/path/to/backup.log 2>&1
```

Before enabling cron, test the exact command interactively and confirm that `secret-tool lookup` works in the scheduled environment. Ensure the include/exclude files, Restic binary, repository, and log path are readable and writable by the cron user.

## Troubleshooting

- `Unsupported operating system`: only `Darwin` and `Linux` are supported.
- A missing `variables/<os>-<type>.sh` error: use exactly `local` or `minio` as the first argument.
- Restic cannot be found: update `variables/macos.sh` or verify `which restic` on Ubuntu.
- Credential lookup fails: verify the Keychain item or Libsecret key and test the command from the same user and session.
- The wrong files are backed up: check the host name and confirm that both machine-specific files exist; otherwise the OS defaults are used.
- launchd does not run: update hard-coded plist paths and create the log directory.
- cron cannot read credentials: provide a DBus/keyring session or use an execution environment that supports Libsecret.
- A repository is locked: run `unlock.sh` only after confirming that no Restic process is still using the repository.

## License

See [LICENSE](LICENSE).
