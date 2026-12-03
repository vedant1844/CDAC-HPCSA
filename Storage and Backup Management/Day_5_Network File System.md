# NFS (Network File System)

## 1. What is NFS?

NFS is a **distributed file system protocol** originally developed by Sun Microsystems in 1984. It lets a client mount a directory from a remote server and use it as if it were a local directory. Applications read and write normally, and the NFS client transparently forwards the operations to the server over the network.

- Works at **file level** (the server owns the file system).
- Runs over **TCP** (and UDP in old v2/v3 setups).
- Built on **RPC** (Remote Procedure Call) and **XDR** (data encoding).
- Native to Linux/Unix; the standard for shared storage in HPC clusters.

## 2. How NFS Works

```
Client app → VFS → NFS client (kernel) → RPC over TCP → NFS server (nfsd) → Server file system (ext4/XFS) → Disk
```

1. The client runs `mount -t nfs server:/export /mnt`.
2. The client contacts the server's mount service and gets a **file handle** for the export root.
3. Every later operation (LOOKUP, READ, WRITE, GETATTR, CREATE, REMOVE) is an RPC call using file handles.
4. The server checks permissions, performs the operation on its local file system, and replies.

A **file handle** is an opaque identifier the server gives the client for a file or directory. It survives server reboots, which is what makes NFSv3 "stateless".

## 3. NFS Versions

| Version | Year | Key points |
|---|---|---|
| **NFSv2** | 1989 | UDP only, 32-bit file sizes, obsolete |
| **NFSv3** | 1995 | 64-bit sizes, async writes, TCP support, **stateless**, needs rpcbind/mountd/statd/lockd |
| **NFSv4.0** | 2000/2003 | **Stateful**, single port **2049**, built-in locking, ACLs, Kerberos, compound operations, pseudo-filesystem root |
| **NFSv4.1** | 2010 | Sessions, **pNFS** (parallel NFS), better performance |
| **NFSv4.2** | 2016 | Server-side copy, sparse files, labeled NFS (SELinux), space reservation |

Check the version in use:

```bash
nfsstat -m
mount | grep nfs
```

## 4. Daemons and Services

| Daemon | Role | Version |
|---|---|---|
| `nfsd` | Handles client file requests (kernel threads) | v3, v4 |
| `rpc.mountd` | Handles mount requests, checks exports | v3 (v4 uses it only for export checks) |
| `rpcbind` (portmapper) | Maps RPC program numbers to ports (port 111) | v3 |
| `rpc.statd` | Lock recovery after crashes (NSM) | v3 |
| `lockd` | File locking (NLM) | v3 |
| `rpc.idmapd` | Maps user names to UIDs/GIDs | v4 |
| `rpc.gssd` | Kerberos authentication | v4 with krb5 |

**Ports**

- NFSv4: only **TCP 2049**
- NFSv3: 2049 + 111 (rpcbind) + dynamic ports for mountd/statd/lockd (can be fixed in `/etc/nfs.conf` or `/etc/sysconfig/nfs`)

This is why NFSv4 is much easier to firewall.

## 5. NFSv3 vs NFSv4

| Feature | NFSv3 | NFSv4 |
|---|---|---|
| State | Stateless | Stateful |
| Ports | Many (111, 2049, dynamic) | Single (2049) |
| Locking | Separate protocol (NLM) | Built in |
| Security | AUTH_SYS (UID/GID trust) | Kerberos supported (krb5, krb5i, krb5p) |
| ACLs | Not in protocol | Supported |
| Identity | Numeric UID/GID | `user@domain` names (idmapd) |
| Operations | One per RPC | Compound (multiple per RPC) |
| Export view | Each export separate | Pseudo-filesystem root |
| Performance over WAN | Chatty | Better |

## 6. Server Configuration

### 6.1 Install and start

```bash
# CentOS/RHEL
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server

# Ubuntu/Debian
sudo apt install -y nfs-kernel-server
sudo systemctl enable --now nfs-server
```

### 6.2 `/etc/exports` syntax

```
<directory>  <client>(<options>)  <client2>(<options>)
```

Examples:

```
/nas/share    192.168.1.0/24(rw,sync,no_subtree_check)
/nas/home     node1(rw,sync,root_squash) node2(ro)
/nas/public   *(ro,all_squash)
/nas/software 10.0.0.0/8(ro,sync,no_root_squash)
```

Client specification can be a hostname, IP, subnet (CIDR), wildcard (`*.lab.local`), or `*` for everyone.

### 6.3 Common export options

| Option | Meaning |
|---|---|
| `rw` / `ro` | Read-write / read-only |
| `sync` | Server replies only after data is committed to disk (safe, slower) |
| `async` | Server replies before commit (faster, risk of data loss on crash) |
| `root_squash` | Remote root is mapped to `nobody` (default, safe) |
| `no_root_squash` | Remote root stays root on the share (risky; lab or trusted use only) |
| `all_squash` | All users mapped to `nobody` |
| `anonuid=` / `anongid=` | UID/GID used for squashed users |
| `no_subtree_check` | Disables subtree checking (better reliability, recommended) |
| `fsid=` | Fixed filesystem ID (needed for some setups and NFSv4 root) |
| `secure` / `insecure` | Require client source port below 1024 or not |
| `sec=` | Security flavor: `sys`, `krb5`, `krb5i`, `krb5p` |

### 6.4 Apply and verify

```bash
sudo exportfs -rav      # re-export all, verbose
sudo exportfs -v        # show active exports
sudo exportfs -ua       # unexport all
showmount -e localhost
```

## 7. Client Configuration

### 7.1 Manual mount

```bash
sudo mkdir -p /mnt/nas
sudo mount -t nfs -o vers=4.2 <SERVER_IP>:/nas/share /mnt/nas
```

### 7.2 Persistent mount (`/etc/fstab`)

```
<SERVER_IP>:/nas/share  /mnt/nas  nfs  defaults,_netdev,vers=4.2  0 0
```

### 7.3 Common mount options

| Option | Meaning |
|---|---|
| `vers=3` / `vers=4.2` | Force a protocol version |
| `hard` (default) | Retry forever if the server is down; processes block but data is safe |
| `soft` | Give up after retries and return an error (risk of data corruption) |
| `timeo=` | Timeout before retry, in tenths of a second |
| `retrans=` | Number of retries |
| `rsize=` / `wsize=` | Read/write block size in bytes (e.g., 1048576) |
| `noatime` | Do not update access times (less traffic) |
| `nofail` | Boot continues if the mount fails |
| `_netdev` | Mount after the network is up |
| `actimeo=` | Attribute cache timeout in seconds |
| `nolock` | Disable locking (only for NFSv3 special cases) |
| `bg` | Retry the mount in the background |

**hard vs soft**: use `hard` for anything that writes important data. `soft` can return I/O errors that applications treat as success or corruption.

## 8. Permissions and Identity Mapping

NFS with `sec=sys` (the default) trusts the **numeric UID/GID** sent by the client.

- If user `alice` is UID 1001 on the client and UID 1002 on the server, she will appear as a different user on the share.
- **Rule**: keep UID/GID consistent across all nodes (LDAP, NIS, FreeIPA, or manually synced `/etc/passwd`). This is critical in HPC clusters.

**Root squashing**

| Setting | Remote root becomes |
|---|---|
| `root_squash` | `nobody` (UID 65534) |
| `no_root_squash` | root (UID 0) on the share |
| `all_squash` | everyone becomes `nobody` |

**NFSv4 idmapping**: names are sent as `user@domain`. Set the same domain on both sides:

```ini
# /etc/idmapd.conf
[General]
Domain = lab.local
```

## 9. Locking and State

- **NFSv3**: locking is handled by separate NLM (`lockd`) and NSM (`statd`) services.
- **NFSv4**: locking is built into the protocol using **leases**. The client must renew its lease (default about 90 seconds); if the server restarts, there is a **grace period** during which clients reclaim their locks.

## 10. Caching and Consistency

NFS uses **close-to-open consistency**: when a file is closed by one client, the next client to open it sees the latest data.

- **Attribute caching**: file metadata is cached for a few seconds (`acregmin`, `acregmax`, `acdirmin`, `acdirmax`, or `actimeo`).
- **Data caching**: data is cached in the client page cache and revalidated at open.
- Different clients may briefly see stale data between open/close cycles.
- NFSv4 **delegations** let the server give a client exclusive caching rights for a file, reducing traffic.

## 11. Security

**Security flavors**

| Flavor | Meaning |
|---|---|
| `sys` | UID/GID trust, no encryption (default) |
| `krb5` | Kerberos authentication |
| `krb5i` | Authentication + integrity checking |
| `krb5p` | Authentication + integrity + **encryption** |

**Best practices**

- Limit exports to specific IPs or subnets, never `*` with `rw`.
- Prefer `root_squash`; use `no_root_squash` only in trusted lab setups.
- Use NFSv4 with Kerberos in untrusted networks.
- Keep NFS traffic on an isolated or private network/VLAN.
- Open only the required ports (2049 for NFSv4) with firewalld or iptables.
- Use `ro` wherever write access is not needed.
- Enable SELinux booleans if needed:

```bash
sudo setsebool -P nfs_export_all_rw 1
sudo setsebool -P use_nfs_home_dirs 1   # for NFS home directories
```

## 12. Firewall

```bash
# NFSv4 only
sudo firewall-cmd --permanent --add-service=nfs
# NFSv3 (full set)
sudo firewall-cmd --permanent --add-service={nfs,mountd,rpc-bind}
sudo firewall-cmd --reload
```

## 13. autofs (On-Demand Mounting)

autofs mounts a share only when it is accessed and unmounts it after idle time. This is useful for NFS home directories on many clients.

```bash
sudo dnf install -y autofs
echo "/nas  /etc/auto.nas  --timeout=300" | sudo tee -a /etc/auto.master
echo "share  -rw,vers=4.2  <SERVER_IP>:/nas/share" | sudo tee /etc/auto.nas
sudo systemctl enable --now autofs
ls /nas/share      # triggers the mount
```

## 14. Performance Tuning

- Use **NFSv4.1/4.2** with TCP.
- Increase block size: `rsize=1048576,wsize=1048576`.
- Increase server threads:

```ini
# /etc/nfs.conf
[nfsd]
threads=16
```

- Use `noatime` on both the server file system and the client mount.
- Use `async` only when losing recent writes on a crash is acceptable.
- Use a fast network (10GbE or higher, jumbo frames MTU 9000 if supported end to end).
- Put the exported file system on fast storage (SSD/NVMe, RAID 10).
- Use **pNFS** or a parallel file system (Lustre, BeeGFS, GPFS) for very large HPC I/O.
- Test throughput:

```bash
dd if=/dev/zero of=/mnt/nas/testfile bs=1M count=1024 oflag=direct
nfsiostat 2
```

## 15. Monitoring and Troubleshooting

```bash
nfsstat -s                 # server statistics
nfsstat -c                 # client statistics
nfsstat -m                 # mount options in use
showmount -e <SERVER_IP>   # exports list (v3)
rpcinfo -p <SERVER_IP>     # RPC services
sudo exportfs -v           # active exports
sudo journalctl -u nfs-server -f
```

| Problem | Likely cause / fix |
|---|---|
| `mount.nfs: access denied by server` | Client not in `/etc/exports`; run `exportfs -rav` |
| `mount.nfs: Connection timed out` | Firewall, server down, wrong IP; check ports 2049/111 |
| `No such file or directory` | Export path wrong or does not exist |
| `Permission denied` on write | Directory permissions, UID/GID mismatch, `root_squash`, SELinux |
| `Stale file handle` | Export or file system changed on the server; `umount` and remount |
| Mount hangs forever | `hard` mount with server down; use `umount -f` or `umount -l` |
| Wrong owner shown (`nobody`) | NFSv4 idmap domain mismatch; fix `idmapd.conf` and clear the cache with `nfsidmap -c` |
| Slow performance | Small `rsize/wsize`, sync writes, network issues, too few nfsd threads |

## 16. NFS in HPC and Slurm Clusters

- `/home` is exported from the head/controller node so every compute node sees the same user files.
- Software trees (`/opt`, `/apps`) are exported read-only to all nodes.
- Slurm requires consistent UIDs/GIDs, a shared `slurm.conf` (or config on every node), and munge keys. NFS is commonly used to share the config and job output.
- Job scripts and output files on NFS rely on close-to-open consistency; avoid heavy small-file I/O on NFS and use local scratch (`/tmp`, `/scratch`) for intermediate data.

## 17. NFS vs Other Protocols

| Feature | NFS | SMB/CIFS | iSCSI | Lustre/BeeGFS |
|---|---|---|---|---|
| Level | File | File | Block | File (parallel) |
| Best for | Linux/Unix sharing | Windows sharing | VM disks, databases | Large HPC I/O |
| Parallel I/O | Limited (pNFS) | No | No | Yes |
| Setup | Easy | Moderate | Moderate | Complex |

## 18. Quick Reference

```bash
# Server
sudo dnf install -y nfs-utils
sudo mkdir -p /nas/share
echo "/nas/share 192.168.1.0/24(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
sudo systemctl enable --now nfs-server
sudo exportfs -rav
sudo firewall-cmd --permanent --add-service=nfs && sudo firewall-cmd --reload

# Client
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nas
sudo mount -t nfs -o vers=4.2 <SERVER_IP>:/nas/share /mnt/nas
echo "<SERVER_IP>:/nas/share /mnt/nas nfs defaults,_netdev,vers=4.2 0 0" | sudo tee -a /etc/fstab
df -h /mnt/nas
```

## 19. Summary

> NFS is a distributed file system protocol that lets clients mount remote directories over a network and access them as local files. It uses RPC over TCP, with the server exporting directories via `/etc/exports`. NFSv3 is stateless and uses several daemons and ports, while NFSv4 is stateful, uses a single port (2049), and supports Kerberos security and ACLs. NFS is widely used in Linux labs and HPC clusters for shared home directories and software.
