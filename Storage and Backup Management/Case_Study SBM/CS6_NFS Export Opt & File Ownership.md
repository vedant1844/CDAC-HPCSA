# NFS Demo Lab: Export Options and File Ownership

## 1. Objective

Configure an NFS share on a server, mount it on a client, and observe how the `all_squash` and `no_root_squash` export options affect file ownership.

## 2. Environment

| Item | Value |
|------|-------|
| OS | CentOS |
| Server IP | 192.168.8.142 |
| Server directory | `/demo` |
| Client mount point | `/nfs-demo` |
| Client user | `neeraz` (UID 1000, GID 1000) |

## 3. Server Configuration

### 3.1 Create the directory and allow others to write

```bash
sudo mkdir /demo
sudo chmod o+w /demo
ls -ld /demo
```

Expected permissions: `drwxr-xrwx`.

### 3.2 Configure the export

Add the following line to `/etc/exports`:

```
/demo *(rw,no_root_squash,all_squash)
```

### 3.3 Start the service, apply the export, open the firewall

```bash
sudo systemctl enable --now nfs-server
sudo exportfs -a
sudo exportfs -v
sudo firewall-cmd --permanent --add-service={nfs,mountd,rpc-bind}
sudo firewall-cmd --reload
```

## 4. Client Configuration

```bash
sudo yum install -y nfs-utils
sudo mkdir /nfs-demo
sudo mount -t nfs 192.168.8.142:/demo /nfs-demo
df -h /nfs-demo
```

## 5. Test 1: Export with `all_squash`

Create one file as root and one as a normal user, then check ownership.

```bash
sudo touch /nfs-demo/root-file
touch /nfs-demo/user-file
ls -l /nfs-demo
ls -ln /nfs-demo
```

**Result:** both files are owned by `nobody:nobody` (UID/GID 65534; `nfsnobody` on CentOS 7).

**Explanation:** `all_squash` maps every client user, including root, to the anonymous user. `no_root_squash` has no visible effect because `all_squash` overrides it.

## 6. Test 2: Export without `all_squash`

### 6.1 Change the export

Edit `/etc/exports` on the server:

```
/demo *(rw,no_root_squash)
```

Reload and verify:

```bash
sudo exportfs -ra
sudo exportfs -v
```

The output must contain `no_root_squash` and must not contain `all_squash`.

### 6.2 Remount and recreate the files

Ownership is stored on the server's disk, so files created earlier remain `nobody:nobody`. Remove them and create new ones.

```bash
sudo umount /nfs-demo
sudo mount -t nfs 192.168.8.142:/demo /nfs-demo
sudo rm -f /nfs-demo/root-file /nfs-demo/user-file
sudo touch /nfs-demo/root-file
touch /nfs-demo/user-file
ls -l /nfs-demo
ls -ln /nfs-demo
```

### 6.3 Observed output

```
$ ls -l /nfs-demo
-rw-r--r-- 1 root   root   0 Dec  3  2026 root-file
-rw-r--r-- 1 neeraz neeraz 0 Dec  3  2026 user-file

$ ls -ln /nfs-demo
-rw-r--r-- 1    0    0 0 Dec  3  2026 root-file
-rw-r--r-- 1 1000 1000 0 Dec  3  2026 user-file
```

## 7. Why UID 1000 Appears

NFS identifies file owners by numeric UID/GID, not by name. Without `all_squash`, the server keeps the UID and GID sent by the client.

- `root-file` shows `0 0` because root's UID/GID is 0.
- `user-file` shows `1000 1000` because `neeraz` is UID 1000 and GID 1000 on the client.
- `ls -ln` prints the raw numbers instead of translating them to names.

Verify on the client:

```bash
id neeraz
```

On the server, `ls -l /demo` shows a name only if the server has a user with UID 1000. Otherwise it shows the number `1000`.

## 8. Summary of Export Options

| Option | Effect |
|--------|--------|
| `rw` | Clients can read and write |
| `no_root_squash` | Client root keeps UID 0 on the server |
| `all_squash` | All client users, including root, map to `nobody` (65534) |

| Export | root-file owner | user-file owner |
|--------|-----------------|-----------------|
| `(rw,no_root_squash,all_squash)` | `nobody:nobody` | `nobody:nobody` |
| `(rw,no_root_squash)` | `root:root` (0:0) | `neeraz:neeraz` (1000:1000) |

## 9. Troubleshooting

| Problem | Fix |
|---------|-----|
| Files still show `nobody` after changing the export | Run `sudo exportfs -ra`, check `exportfs -v`, remount, and recreate the files |
| `Permission denied` creating a file | Run `sudo chmod o+w /demo` on the server |
| `umount: not mounted` | The share was not mounted; mount it again |
| Names differ between server and client | Compare `id <user>` on both machines; UIDs must match |

## 10. Conclusion

The `all_squash` option forces all client users to the anonymous user, while omitting it preserves the real client UID/GID on the server. Since NFS relies on numeric IDs, UIDs should be kept consistent across server and client.
