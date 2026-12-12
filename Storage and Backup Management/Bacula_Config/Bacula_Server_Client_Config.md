# Bacula Backup Server and Client Configuration on Ubuntu Server 24.04 LTS

| Item | Value |
|------|-------|
| Document type | Technical configuration guide |
| Platform | Ubuntu Server 24.04 LTS (Noble Numbat) |
| Software | Bacula 9.6.x (Ubuntu repository package) |
| Catalog database | PostgreSQL |
| Scope | Backup server (Director + Storage Daemon + Console) and one backup client (File Daemon) |

---

## 1. Overview

Bacula is a network backup system built from several cooperating daemons.

| Component | Daemon / Binary | Runs on | Default Port | Role |
|-----------|-----------------|---------|--------------|------|
| Director | `bacula-dir` | Server | 9101 | Schedules and controls all jobs |
| Storage Daemon | `bacula-sd` | Server | 9103 | Writes backup data to disk or tape |
| File Daemon | `bacula-fd` | Client (and server) | 9102 | Reads files on the machine being backed up |
| Console | `bconsole` | Server | n/a | Command-line interface to the Director |
| Catalog | PostgreSQL | Server | 5432 (local) | Stores job, file and volume metadata |

### 1.1 Data flow

```
                       +---------------------------+
   bconsole ---------> |   Director (bacula-dir)   |
                       |       port 9101           |
                       +------+------------+-------+
                              |            |
                  (9102) job  |            | (9103) job
                  control     |            | control
                              v            v
                    +-------------+   +------------------+
                    | File Daemon |-->| Storage Daemon   |
                    | (client)    |   | (bacula-sd)      |
                    +-------------+   +------------------+
                         backup data flows FD -> SD directly (port 9103)
```

> **Important:** the File Daemon connects **directly** to the Storage Daemon to send backup data. The Storage
> address configured in the Director must therefore be an IP address or hostname that the **client** can reach.
> Using `localhost` here is the most common cause of failed backups.

---

## 2. Lab Environment and Variables

Replace the example values below with the values of your environment and use them consistently.

| Role | Hostname | IP Address | Notes |
|------|----------|------------|-------|
| Backup server | `backup-srv` | `192.168.8.10` | Director, Storage Daemon, Console, Catalog |
| Backup client | `client1` | `192.168.8.20` | File Daemon only |

| Name used in this guide | Meaning |
|-------------------------|---------|
| `backup-srv-dir` | Director resource name (default is `<hostname>-dir`) |
| `backup-srv-sd` | Storage Daemon resource name (default is `<hostname>-sd`) |
| `backup-srv-fd` | File Daemon on the server (default is `<hostname>-fd`) |
| `client1-fd` | File Daemon on the client |
| `/bacula/backup` | Directory on the server where backup volumes are stored |

---

## 3. Prerequisites

1. Two Ubuntu Server 24.04 machines with static IP addresses and network connectivity to each other.
2. `sudo` privileges on both machines.
3. Enough free disk space on the server for the backup volumes (use a dedicated disk or LVM volume in production).
4. Time synchronized on both machines (clock drift causes confusing retention and scheduling behaviour).

### 3.1 Set hostnames and name resolution (both machines)

On the server:

```bash
sudo hostnamectl set-hostname backup-srv
```

On the client:

```bash
sudo hostnamectl set-hostname client1
```

On **both** machines, add entries to `/etc/hosts`:

```bash
sudo tee -a /etc/hosts <<'EOF'
192.168.8.10   backup-srv
192.168.8.20   client1
EOF
```

Verify:

```bash
ping -c 2 backup-srv
ping -c 2 client1
```

### 3.2 Update the system (both machines)

```bash
sudo apt update && sudo apt upgrade -y
sudo timedatectl set-ntp true
timedatectl | grep -E "synchronized|NTP"
```

---

# PART A: BACKUP SERVER CONFIGURATION

Perform all steps in this part on **backup-srv**.

## 4. Install PostgreSQL (Catalog Database)

```bash
sudo apt install -y postgresql
sudo systemctl enable --now postgresql
sudo systemctl status postgresql --no-pager
```

Expected: `Active: active (exited)` or `active (running)`.

## 5. Install Bacula Server Packages

```bash
sudo apt install -y bacula bacula-client bacula-console
```

During installation the `dbconfig-common` wizard appears:

| Prompt | Answer |
|--------|--------|
| Configure database for bacula-director-pgsql with dbconfig-common? | **Yes** |
| Password of the database's administrative user | Leave empty (uses local `postgres` account) |
| Password for the bacula database user | Leave empty to auto-generate |

> If the wizard does not appear (for example the packages were installed non-interactively), run
> `sudo dpkg-reconfigure bacula-director-pgsql` to create and populate the catalog.

Verify the installed version and that the catalog exists:

```bash
bacula-dir -? 2>&1 | head -n 2
sudo -u postgres psql -lqt | cut -d '|' -f 1 | grep bacula
```

Expected: a database named `bacula` is listed.

Stop the services while they are being configured:

```bash
sudo systemctl stop bacula-director bacula-sd bacula-fd
```

## 6. Create the Backup Storage Directory

```bash
sudo mkdir -p /bacula/backup /bacula/restore
sudo chown -R bacula:tape /bacula
sudo chmod -R 750 /bacula
ls -ld /bacula/backup
```

Expected: owner `bacula`, group `tape`, mode `drwxr-x---`.

## 7. Note the Existing Resource Names and Passwords

The package generates random passwords and names during installation. Display them before editing anything:

```bash
sudo grep -E "^\s*(Name|Password|Address|DirAddress|SDAddress|FDAddress)" /etc/bacula/bacula-dir.conf | head -n 40
sudo grep -E "^\s*(Name|Password|SDAddress)" /etc/bacula/bacula-sd.conf
sudo grep -E "^\s*(Name|Password|FDAddress)" /etc/bacula/bacula-fd.conf
sudo grep -E "^\s*(Name|Password|Address)" /etc/bacula/bconsole.conf
```

Confirm the **Director name** (the `Name =` value in the `Director { }` block), for example `backup-srv-dir`. This guide
assumes the defaults; if yours differ, use your own names everywhere.

Back up the original configuration files:

```bash
sudo mkdir -p /etc/bacula/orig
sudo cp -a /etc/bacula/*.conf /etc/bacula/orig/
```

## 8. Configure the Storage Daemon (`bacula-sd.conf`)

```bash
sudo nano /etc/bacula/bacula-sd.conf
```

### 8.1 Storage resource: listen on the server IP

Locate the `Storage { }` block and set `SDAddress` to the server's IP so that clients can connect:

```
Storage {
  Name = backup-srv-sd
  SDPort = 9103
  WorkingDirectory = "/var/lib/bacula"
  Pid Directory = "/run/bacula"
  Maximum Concurrent Jobs = 20
  SDAddress = 192.168.8.10
}
```

### 8.2 Device resource: point to the storage directory

Locate the `Device { Name = FileStorage ... }` block and set the archive device:

```
Device {
  Name = FileStorage
  Media Type = File
  Archive Device = /bacula/backup
  LabelMedia = yes;
  Random Access = Yes;
  AutomaticMount = yes;
  RemovableMedia = no;
  AlwaysOpen = no;
  Maximum Concurrent Jobs = 5
}
```

> Keep the existing `Director { }` block in this file unchanged. Its `Password` must match the `Storage` resource
> password in `bacula-dir.conf` (Section 9.1).

Test the file syntax:

```bash
sudo bacula-sd -t -c /etc/bacula/bacula-sd.conf && echo "SD config OK"
```

No output other than `SD config OK` means the file is valid.

## 9. Configure the Director (`bacula-dir.conf`)

```bash
sudo nano /etc/bacula/bacula-dir.conf
```

### 9.1 Storage resource: use the server IP, not localhost

Find the `Storage { Name = File1 ... }` block and set `Address` to the **server IP or resolvable hostname**.
Leave the existing `Password` value untouched (it already matches `bacula-sd.conf`):

```
Storage {
  Name = File1
  Address = 192.168.8.10                # NOT localhost: the client connects to this address
  SDPort = 9103
  Password = "<keep the generated value>"
  Device = FileStorage
  Media Type = File
}
```

### 9.2 Add the client resource

Generate a strong password for the client:

```bash
openssl rand -hex 24
```

Add the following block (paste your generated value into `Password`):

```
Client {
  Name = client1-fd
  Address = 192.168.8.20
  FDPort = 9102
  Catalog = MyCatalog
  Password = "PASTE_GENERATED_CLIENT_PASSWORD"
  File Retention = 60 days
  Job Retention = 6 months
  AutoPrune = yes
  Maximum Concurrent Jobs = 5
}
```

### 9.3 Add a FileSet for the client

```
FileSet {
  Name = "Client1-Set"
  Include {
    Options {
      signature = MD5
      compression = GZIP
    }
    File = /etc
    File = /home
    File = /var/www
  }
  Exclude {
    File = /var/lib/bacula
    File = /proc
    File = /tmp
    File = /sys
    File = /dev
    File = /run
    File = /.journal
    File = /.fsck
  }
}
```

> Directories listed in `File =` that do not exist on the client only produce a warning. Adjust the list to the
> data that must be protected.

### 9.4 Add the backup job for the client

The default configuration already defines `JobDefs { Name = "DefaultJob" }` (using storage `File1`, pool `File` and
the `WeeklyCycle` schedule). Reuse it:

```
Job {
  Name = "BackupClient1"
  JobDefs = "DefaultJob"
  Client = client1-fd
  FileSet = "Client1-Set"
}
```

Check that the referenced defaults exist:

```bash
sudo grep -nE "Name = \"?(DefaultJob|WeeklyCycle|File|MyCatalog)\"?" /etc/bacula/bacula-dir.conf
```

### 9.5 Add a restore job (if not present)

Check whether a restore job exists:

```bash
sudo grep -n "RestoreFiles" /etc/bacula/bacula-dir.conf
```

If it is missing, add:

```
Job {
  Name = "RestoreFiles"
  Type = Restore
  Client = backup-srv-fd
  Storage = File1
  FileSet = "Client1-Set"
  Pool = File
  Messages = Standard
  Where = /bacula/restore
}
```

### 9.6 Pool settings (review)

The default `File` pool is suitable. Review it and adjust retention to site policy:

```
Pool {
  Name = File
  Pool Type = Backup
  Recycle = yes
  AutoPrune = yes
  Volume Retention = 365 days
  Maximum Volume Bytes = 50G
  Maximum Volumes = 100
  Label Format = "Vol-"
}
```

### 9.7 Validate the Director configuration

```bash
sudo bacula-dir -t -c /etc/bacula/bacula-dir.conf && echo "Director config OK"
```

Fix any reported error (a missing brace or an unknown resource name are the usual causes) before continuing.

## 10. Configure the Console (`bconsole.conf`)

The package configures the console automatically. Confirm that it points at the Director:

```bash
sudo cat /etc/bacula/bconsole.conf
```

Expected content (password is generated and must match the `Director` resource password in `bacula-dir.conf`):

```
Director {
  Name = backup-srv-dir
  DIRport = 9101
  address = localhost
  Password = "<generated>"
}
```

## 11. Start and Enable the Server Services

```bash
sudo systemctl enable --now bacula-sd
sudo systemctl enable --now bacula-fd
sudo systemctl enable --now bacula-director
sudo systemctl status bacula-sd bacula-fd bacula-director --no-pager
```

Expected: all three services `active (running)`.

Confirm that the daemons are listening:

```bash
sudo ss -tlnp | grep -E ':(9101|9102|9103)\b'
```

Expected: `bacula-dir` on 9101, `bacula-fd` on 9102, `bacula-sd` on 9103.

---

# PART B: BACKUP CLIENT CONFIGURATION

Perform all steps in this part on **client1**.

## 12. Install the File Daemon

```bash
sudo apt update
sudo apt install -y bacula-fd
```

> The client's Bacula version should be the same as, or older than, the Director's version. Installing both from the
> Ubuntu 24.04 repository guarantees this.

Stop the service before editing:

```bash
sudo systemctl stop bacula-fd
sudo cp -a /etc/bacula/bacula-fd.conf /etc/bacula/bacula-fd.conf.orig
```

## 13. Configure the File Daemon (`bacula-fd.conf`)

Replace the contents of the file with the following. The three values that **must** match the server are the Director
name, the password and the client name.

```bash
sudo nano /etc/bacula/bacula-fd.conf
```

```
#
# Bacula File Daemon configuration for client1
#

Director {
  Name = backup-srv-dir                     # must equal the Director name on the server
  Password = "PASTE_GENERATED_CLIENT_PASSWORD"   # must equal Client password in bacula-dir.conf
}

FileDaemon {
  Name = client1-fd                         # must equal Client Name in bacula-dir.conf
  FDport = 9102
  WorkingDirectory = /var/lib/bacula
  Pid Directory = /run/bacula
  Maximum Concurrent Jobs = 20
  FDAddress = 192.168.8.20
}

Messages {
  Name = Standard
  director = backup-srv-dir = all, !skipped, !restored, !saved
}
```

> Remove or comment out any other `Director { }` block (for example a `-mon` monitor entry) that remains from the
> default file, unless it is intentionally used.

Validate and start:

```bash
sudo bacula-fd -t -c /etc/bacula/bacula-fd.conf && echo "FD config OK"
sudo systemctl enable --now bacula-fd
sudo systemctl status bacula-fd --no-pager
sudo ss -tlnp | grep 9102
```

Expected: service `active (running)` and a listener on `192.168.8.20:9102`.

## 14. Firewall Configuration

### 14.1 On the client

Allow the Director (server) to reach the File Daemon:

```bash
sudo ufw allow from 192.168.8.10 to any port 9102 proto tcp
```

### 14.2 On the server

Allow the clients to reach the Storage Daemon (backup data) and allow the Director to reach the local daemons:

```bash
sudo ufw allow from 192.168.8.0/24 to any port 9103 proto tcp
```

If `ufw` is not already enabled and SSH access is required, allow SSH first and then enable it:

```bash
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status numbered
```

### 14.3 Connectivity test (from the server)

```bash
nc -zv 192.168.8.20 9102
```

Expected: `Connection to 192.168.8.20 9102 port [tcp/*] succeeded!`

And from the client:

```bash
nc -zv 192.168.8.10 9103
```

---

# PART C: ACTIVATE AND VERIFY

Perform the following on **backup-srv**.

## 15. Reload the Director

After the client is reachable, restart the Director so that the new configuration is read:

```bash
sudo bacula-dir -t -c /etc/bacula/bacula-dir.conf && sudo systemctl restart bacula-director
sudo systemctl status bacula-director --no-pager
```

## 16. Open the Bacula Console

```bash
sudo bconsole
```

Expected prompt:

```
Connecting to Director localhost:9101
1000 OK: 103 backup-srv-dir Version: 9.6.7 (...)
Enter a period to cancel a command.
*
```

### 16.1 Verify all daemons

At the `*` prompt:

```
status dir
status storage=File1
status client=client1-fd
```

Each command must return a status report without `Connection refused`, `authorization problem` or
`Unable to authenticate` errors.

### 16.2 Label a volume (first run only)

Because the pool defines `Label Format = "Vol-"`, volumes are labelled automatically when a job needs one. To label
a volume manually and check the pool:

```
label
```

Choose storage `File1`, enter volume name `Vol-0001`, pool `File`. Then:

```
list volumes
list pools
```

## 17. Run the First Backup

Still inside `bconsole`:

```
run job=BackupClient1 level=Full yes
```

Follow progress:

```
status client=client1-fd
status dir
messages
```

Expected in `messages` when finished:

```
  Termination:            Backup OK
```

List the completed jobs:

```
list jobs
list jobid=1
list files jobid=1
```

Exit the console with `quit`.

### 17.1 Verify on disk

```bash
ls -lh /bacula/backup
```

Expected: a volume file such as `Vol-0001` with a non-zero size.

### 17.2 Run an incremental backup

Create a test file on the client and back it up:

```bash
# on client1
echo "bacula test $(date)" | sudo tee /home/bacula-test.txt
```

```
# in bconsole on backup-srv
run job=BackupClient1 level=Incremental yes
messages
```

Expected: `Backup OK` and `SD Files Written: 1` (or a small number of changed files).

## 18. Backup Schedule

The default `WeeklyCycle` schedule runs a Full backup on the first Sunday of the month, Differential on other
Sundays, and Incremental on remaining days at 23:05 (and a catalog backup at 23:10). Review it:

```bash
sudo grep -A6 "Schedule {" /etc/bacula/bacula-dir.conf
```

To change the schedule, edit the `Schedule { Name = "WeeklyCycle" ... }` block, validate, and reload:

```
Schedule {
  Name = "WeeklyCycle"
  Run = Full 1st sun at 23:05
  Run = Differential 2nd-5th sun at 23:05
  Run = Incremental mon-sat at 23:05
}
```

```bash
sudo bacula-dir -t -c /etc/bacula/bacula-dir.conf && sudo systemctl restart bacula-director
```

---

# PART D: RESTORE PROCEDURE

## 19. Restore Files to the Server

In `bconsole`:

```
restore
```

Choose **option 5**: *Select the most recent backup for a client*, then select `client1-fd` and the FileSet
`Client1-Set`.

Inside the file-selection shell (`$`):

```
cd /home
mark bacula-test.txt
ls
done
```

Before running, Bacula shows the job summary. Verify `Where: /bacula/restore` and confirm:

```
yes
```

Monitor with:

```
messages
```

Expected: `Restore OK`.

Verify the restored data on the server:

```bash
find /bacula/restore -name bacula-test.txt -exec cat {} \;
```

## 20. Restore Files Back to the Client

To restore directly to the client, modify the job before running it. At the final confirmation prompt choose
`mod` and change:

| Parameter | Value |
|-----------|-------|
| Client | `client1-fd` (restore target) |
| Where | `/tmp/bacula-restores` (a safe directory on the client) |

Restoring to `/` overwrites live data. Always restore to a temporary location first and copy files into place after
checking them.

---

# PART E: OPERATIONS AND TROUBLESHOOTING

## 21. Useful Commands

| Task | Command |
|------|---------|
| Check all service states | `sudo systemctl status bacula-director bacula-sd bacula-fd` |
| Validate Director config | `sudo bacula-dir -t -c /etc/bacula/bacula-dir.conf` |
| Validate SD config | `sudo bacula-sd -t -c /etc/bacula/bacula-sd.conf` |
| Validate FD config | `sudo bacula-fd -t -c /etc/bacula/bacula-fd.conf` |
| Reload configuration without restart | `reload` (inside bconsole) |
| List recent jobs | `list jobs` |
| Show job details | `list joblog jobid=<id>` |
| Cancel a running job | `cancel jobid=<id>` |
| List volumes in all pools | `list volumes` |
| Show daemon logs | `sudo journalctl -u bacula-director -u bacula-sd -u bacula-fd -n 100 --no-pager` |
| Bacula log file | `sudo tail -n 100 /var/log/bacula/bacula.log` |

## 22. Troubleshooting

| Symptom | Likely cause | Resolution |
|---------|--------------|------------|
| `Connection refused` to client on port 9102 | `bacula-fd` stopped, wrong `FDAddress`, or firewall | `systemctl status bacula-fd`, `ss -tlnp \| grep 9102`, check `ufw` rules |
| `Unable to authenticate with File daemon` / `Authorization problem` | Password mismatch between Director `Client` resource and client `Director` resource | Make both `Password` values identical, then restart both daemons |
| `Director name ... not found` / `Bad hello` on the client | `Director { Name = }` in `bacula-fd.conf` differs from the real Director name | Use the exact name shown in `bacula-dir.conf` |
| Job stays at `Waiting on Storage` or fails with `Connect failure` to SD | Storage `Address` is `localhost` or SD listens only on `127.0.0.1` | Set the Director `Storage` address and `SDAddress` to the server IP (Sections 8.1 and 9.1) |
| `Cannot open "/nonexistent/path/..."` | Default `Archive Device` not changed | Set `Archive Device = /bacula/backup` and fix ownership (Sections 6 and 8.2) |
| `Permission denied` writing volume | Wrong ownership on the storage directory | `sudo chown -R bacula:tape /bacula/backup` |
| `Fatal error: Could not open Catalog "MyCatalog"` | Database not created or PostgreSQL stopped | `sudo systemctl start postgresql`, `sudo dpkg-reconfigure bacula-director-pgsql` |
| `Warning: Cannot stat /some/dir` | Directory in `FileSet` does not exist on the client | Remove or correct the path in the FileSet |
| `No Volume available` / `Waiting for appendable volume` | No labelled volume in the pool | Run `label` or confirm `Label Format` is set in the pool |
| Changes to `bacula-dir.conf` seem ignored | Configuration not reloaded or syntax error | Run `bacula-dir -t -c`, then `reload` in bconsole or restart the Director |

### 22.1 Debug mode

Run a daemon in the foreground with verbose output to see the exact failure (stop the service first):

```bash
sudo systemctl stop bacula-fd
sudo -u bacula bacula-fd -f -d 100 -c /etc/bacula/bacula-fd.conf
```

Press `Ctrl+C` to stop and then start the service again with `systemctl start bacula-fd`.

## 23. Production Recommendations

1. Place `/bacula/backup` on a dedicated disk or LVM volume, separate from the operating system.
2. Enable TLS between the Director, Storage Daemon and File Daemons on untrusted networks.
3. Restrict ports 9101-9103 with firewall rules to known addresses only.
4. Back up the catalog (the default `BackupCatalog` job) and keep a copy of `/etc/bacula` off-site.
5. Test a full restore at regular intervals; a backup is only proven by a successful restore.
6. Monitor job results (configure the `mail` or `mailcommand` entry in the `Messages` resource).
7. Document the generated passwords in a secure password manager, never in plain-text files on shared systems.

## 24. Adding Further Clients

For each additional client:

1. Install `bacula-fd` on the client and configure `bacula-fd.conf` as in Section 13 with a unique `Name`
   (for example `client2-fd`) and a new generated password.
2. On the server, add a new `Client { }` resource, a `FileSet { }` and a `Job { }` as in Sections 9.2 to 9.4.
3. Validate with `bacula-dir -t -c`, run `reload` in `bconsole`, and verify with `status client=client2-fd`.

---

## 25. Configuration Summary Checklist

| # | Check | Done |
|---|-------|------|
| 1 | Hostnames and `/etc/hosts` configured on both machines | ☐ |
| 2 | PostgreSQL installed and `bacula` database created | ☐ |
| 3 | `/bacula/backup` created and owned by `bacula:tape` | ☐ |
| 4 | `bacula-sd.conf`: `SDAddress` set to server IP, `Archive Device = /bacula/backup` | ☐ |
| 5 | `bacula-dir.conf`: Storage `Address` set to server IP | ☐ |
| 6 | `bacula-dir.conf`: Client, FileSet and Job added for the client | ☐ |
| 7 | `bacula-fd.conf` on client: Director name and password match the server | ☐ |
| 8 | Firewall allows 9102 (server to client) and 9103 (client to server) | ☐ |
| 9 | All three server daemons and the client daemon are active | ☐ |
| 10 | `status client=client1-fd` returns a valid report | ☐ |
| 11 | Full backup finished with `Backup OK` | ☐ |
| 12 | Test restore finished with `Restore OK` | ☐ |

---

*End of document.*
