# NFS Lab: Read-Only Share (`/reports`)

## 1. Objective

- Create the directory `/reports` on the NFS server.
- Create a file inside it and give **others** write permission.
- Export the directory as **read-only**.
- Mount it on the client at `/nfs-report`.
- Verify whether a file can be created from the client.

## 2. Environment

| Item | Value |
|------|-------|
| OS | CentOS |
| NFS Server | `nfs-srv` (192.168.8.142) |
| NFS Client | `sbm` |
| Shared directory (server) | `/reports` |
| Mount point (client) | `/nfs-report` |
| Export option | `ro` (read-only) |
| Protocol | NFS |

## 3. Prerequisites

The NFS packages and firewall rules from the earlier NFS lab must already be in place.

**Server:**

```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now rpcbind nfs-server
sudo firewall-cmd --permanent --add-service={nfs,rpc-bind,mountd}
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

Expected: the list includes `mountd nfs rpc-bind`.

**Client:**

```bash
sudo dnf install -y nfs-utils
```

## 4. Server Configuration

### Step 1: Create the directory and a file

```bash
sudo mkdir -p /reports
echo "Server report" | sudo tee /reports/report1.txt
```

### Step 2: Give "others" write permission

```bash
sudo chmod o+w /reports /reports/report1.txt
ls -ld /reports
ls -l /reports
```

Expected output:

```
drwxr-xrwx. 2 root root 24 ... /reports
-rw-r--rw-. 1 root root 14 ... report1.txt
```

### Step 3: Export as read-only

```bash
echo '/reports *(ro,sync,no_root_squash,no_subtree_check)' | sudo tee -a /etc/exports
sudo exportfs -rav
sudo exportfs -v | grep reports
```

Expected output:

```
exporting *:/reports
/reports  <world>(sync,wdelay,hide,no_subtree_check,sec=sys,ro,secure,no_root_squash,no_all_squash)
```

### Step 4: Restart the NFS service

```bash
sudo systemctl restart nfs-server
sudo systemctl status nfs-server --no-pager
```

## 5. Client Configuration

### Step 1: Verify the export is visible

```bash
showmount -e 192.168.8.142
```

Expected output:

```
Export list for 192.168.8.142:
/reports *
```

### Step 2: Create the mount point and mount

```bash
sudo mkdir -p /nfs-report
sudo mount -t nfs 192.168.8.142:/reports /nfs-report
```

### Step 3: Verify the mount

```bash
mount | grep nfs-report
df -h /nfs-report
ls -l /nfs-report
cat /nfs-report/report1.txt
```

Expected output: the mount line shows `ro`, and `report1.txt` is listed and readable.

### Step 4 (optional): Persistent mount

```bash
echo '192.168.8.142:/reports /nfs-report nfs defaults,_netdev 0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

## 6. Test: Create a File from the Client

```bash
touch /nfs-report/newfile.txt
sudo touch /nfs-report/newfile2.txt
echo "test" | sudo tee /nfs-report/report1.txt
```

Expected output (all attempts fail):

```
touch: cannot touch '/nfs-report/newfile.txt': Read-only file system
touch: cannot touch '/nfs-report/newfile2.txt': Read-only file system
tee: /nfs-report/report1.txt: Read-only file system
```

## 7. Result

| Test | Result |
|------|--------|
| Read `report1.txt` on client | Success |
| Create a file as normal user | Failed (Read-only file system) |
| Create a file as root (`sudo`) | Failed (Read-only file system) |
| Modify existing file | Failed (Read-only file system) |

## 8. Explanation

File permissions and NFS export options are checked independently:

- `chmod o+w` grants write permission at the **filesystem** level.
- The `ro` export option enforces read-only access at the **NFS** level.

The export option takes precedence, so no client user can write, including root, even though "others" have write permission on the server's directory.

## 9. Troubleshooting

| Problem | Check / Fix |
|---------|-------------|
| `showmount`: No route to host | Firewall on server: `sudo firewall-cmd --list-services` must include `mountd nfs rpc-bind` |
| Export not listed | `sudo exportfs -rav` and `sudo exportfs -v` on server |
| Mount fails | `systemctl status nfs-server rpcbind` on server; `ping 192.168.8.142` from client |
| Need write access | Change `ro` to `rw` in `/etc/exports`, run `sudo exportfs -rav`, then remount on client |

## 10. Cleanup (optional)

**Client:**

```bash
sudo umount /nfs-report
sudo sed -i '\|/nfs-report|d' /etc/fstab
```

**Server:**

```bash
sudo sed -i '\|^/reports |d' /etc/exports
sudo exportfs -rav
```

## 11. Conclusion

The `/reports` directory was exported from the NFS server as read-only and mounted on the client at `/nfs-report`. The client can read the shared files but cannot create or modify any, confirming that the `ro` export option overrides the filesystem's "others write" permission.
