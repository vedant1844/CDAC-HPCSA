# NFS Lab (CentOS Setup)

## Objective

Configure an NFS server on CentOS, export a directory, and mount it on a client VM. Verify file sharing and observe file ownership and permissions across the NFS mount.

## Lab Environment

| Item | Value |
|---|---|
| OS | CentOS (2 VMs) |
| Server hostname | `nfs-srv` |
| Server IP | `192.168.8.142` |
| Client | CentOS VM (same network) |
| Exported directory | `/hpcsa-data` |
| Client mount point | `/nfs-data` |

## Step 1: Prepare the VMs

1. Create 2 CentOS VMs: one NFS server (`nfs-srv`), one client.
2. Confirm both VMs can ping each other.

```bash
ping -c 4 192.168.8.142
```

Expected: 0% packet loss from both directions.

---

## Step 2: Configure the NFS Server (`nfs-srv`)

### 2.1 Install NFS utilities

```bash
sudo yum install nfs-utils -y
```

### 2.2 Create the shared directory and a test file

```bash
sudo mkdir /hpcsa-data
sudo nano /hpcsa-data/test.txt
```

Write some text in the file, then save and exit.

### 2.3 Configure the export

```bash
sudo nano /etc/exports
```

Add this line:

```
/hpcsa-data *(rw)
```

### 2.4 Start the NFS service

```bash
sudo systemctl start nfs-server
sudo systemctl status nfs-server
```

> **Note:** The service name is `nfs-server` (not `nfs-srv`; `nfs-srv` is only the VM hostname).

### 2.5 Apply the export

Run this after every change to `/etc/exports`:

```bash
sudo exportfs -a
```

### 2.6 Verify the export

```bash
showmount -e 192.168.8.142
```

The IP can also be a remote server's IP when run from another machine.

### 2.7 Configure the firewall for NFS

Check that the NFS services are known to firewalld:

```bash
sudo firewall-cmd --get-services
sudo firewall-cmd --get-services | grep nfs
```

Allow NFS:

```bash
sudo firewall-cmd --add-service={nfs,nfs3}
```

---

## Step 3: Install NFS Utilities on the Client

```bash
sudo yum install nfs-utils -y
showmount -e 192.168.8.142
```

At this point `showmount` may fail or time out because `rpc-bind` and `mountd` are not yet allowed through the server firewall. Fix this in Step 4.

---

## Step 4: Open the Remaining Firewall Services (Server)

```bash
sudo firewall-cmd --get-services | grep rpc
sudo firewall-cmd --add-service=rpc-bind
sudo firewall-cmd --add-service=mountd
```

> **Persistence:** These commands are runtime-only and are lost on reload or reboot. To make them permanent, add `--permanent` to each command and then run `sudo firewall-cmd --reload`.

---

## Step 5: Mount the Share on the Client

```bash
showmount -e 192.168.8.142
sudo mkdir /nfs-data
sudo mount -t nfs 192.168.8.142:/hpcsa-data /nfs-data
cd /nfs-data/
ls
```

Expected: `showmount` lists `/hpcsa-data *`, and `ls` shows `test.txt` created on the server.

To confirm the mount:

```bash
df -hT /nfs-data
```

---

## Step 6: Test Write Permissions

### 6.1 Server: allow others to write

Without this, the client cannot write to the share (the directory is owned by root with no write permission for others).

```bash
sudo chmod o+w /hpcsa-data/
```

### 6.2 Client: create files and check ownership

```bash
cd /nfs-data
sudo nano client1.txt
```

Write some text, save, and exit.

```bash
nano admin.txt
```

Write some text, save, and exit.

```bash
ls -l /nfs-data
```

### Observations

- **`client1.txt` (created with `sudo`):** Created as root on the client. NFS applies `root_squash` by default, so the server maps client root to the anonymous user. The owner and group appear as `nobody` (or `nfsnobody`).
- **`admin.txt` (created without `sudo`):** Created as the regular client user. The owner is shown by that user's UID. If the same UID/username does not exist on the server, the server displays the numeric UID.

Verify on the server:

```bash
ls -l /hpcsa-data
```

---

## Command Summary

### Server (`nfs-srv`)

```bash
sudo yum install nfs-utils -y
sudo mkdir /hpcsa-data
echo "NFS test file" | sudo tee /hpcsa-data/test.txt
echo "/hpcsa-data *(rw)" | sudo tee -a /etc/exports
sudo systemctl enable --now nfs-server
sudo exportfs -a
sudo firewall-cmd --permanent --add-service={nfs,nfs3,rpc-bind,mountd}
sudo firewall-cmd --reload
sudo chmod o+w /hpcsa-data/
showmount -e 192.168.8.142
```

### Client

```bash
sudo yum install nfs-utils -y
showmount -e 192.168.8.142
sudo mkdir /nfs-data
sudo mount -t nfs 192.168.8.142:/hpcsa-data /nfs-data
ls /nfs-data
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `showmount` times out or `clnt_create: RPC: Port mapper failure` | Firewall blocking `rpc-bind`/`mountd` | Add `rpc-bind` and `mountd` services (Step 4) |
| `mount.nfs: access denied by server` | Export missing or not applied | Check `/etc/exports`, then `sudo exportfs -a` |
| `Permission denied` when writing from client | Directory not writable by others | `sudo chmod o+w /hpcsa-data/` on server |
| Files show as `nobody` | `root_squash` default | Expected behavior for client root |

## Conclusion

An NFS share (`/hpcsa-data`) was exported from `nfs-srv`, firewall services were opened, and the share was mounted on the client at `/nfs-data`. Read and write access was verified, and file ownership behavior across NFS (including root squashing) was observed.
