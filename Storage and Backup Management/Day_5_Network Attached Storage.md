# NAS (Network Attached Storage) and NFS

## 1. What is NAS?

NAS is a dedicated storage system connected to a network that provides **file-level** access to data for multiple clients. Users and servers access shared files over standard network protocols, without the storage being physically attached to their machine.

It works like a specialized file server: it has its own CPU, RAM, OS, network interface, and disks, and its only job is storing and serving files.

## 2. Key Characteristics

- **File-level storage**: clients see folders and files, not raw disk blocks.
- **Network-based**: accessed over Ethernet (LAN/WAN) using TCP/IP.
- **Centralized**: one storage pool shared by many users.
- **Protocol-driven**: uses NFS, SMB/CIFS, FTP, HTTP, etc.
- **Dedicated OS**: e.g., TrueNAS, Synology DSM, or plain Linux with NFS/Samba.
- **Easy to manage**: simpler than SAN.

## 3. Architecture

```
 Client 1 ─┐
 Client 2 ─┼── Ethernet Switch ── NAS Head (OS + file protocols)
 Client 3 ─┘                            │
                                  Storage (RAID/LVM)
                                  [Disk][Disk][Disk]
```

| Component | Role |
|---|---|
| NAS head/controller | CPU, RAM, NIC, and OS that handle file requests |
| Storage | HDD/SSD/NVMe, usually in RAID for redundancy |
| File system | ext4, XFS, ZFS, Btrfs on the NAS |
| Network protocols | Expose the file system to clients |
| Management layer | Users, permissions, quotas, snapshots, monitoring |

## 4. How NAS Works

1. The client sends a file request (read/write/open) over the network.
2. The NAS protocol service (NFS/SMB) receives it.
3. The NAS checks authentication and permissions.
4. The NAS file system translates the request to disk blocks.
5. Data is read/written on the disks and returned to the client.

The **NAS manages the file system**; the client only sees files.

## 5. NAS Protocols

| Protocol | Used by | Notes |
|---|---|---|
| **NFS** | Linux/Unix | Native Unix permissions, mounted into the directory tree. v3 is stateless; v4 is stateful, more secure, firewall-friendly |
| **SMB/CIFS** | Windows (Linux via Samba) | Windows file sharing, AD integration |
| **AFP** | Legacy macOS | Mostly replaced by SMB |
| **FTP/SFTP** | Any | File transfer, not true mounting |
| **HTTP/WebDAV** | Any | Web-based access |

## 6. NFS Overview

- The server exports directories via `/etc/exports`.
- Clients mount them with `mount -t nfs`.
- Daemons: `nfsd`, `mountd`, `rpcbind` (v3), `statd`, `lockd`.
- Export options: `rw/ro`, `sync/async`, `root_squash/no_root_squash`.
- Widely used in HPC clusters for shared `/home` and software directories (e.g., Slurm clusters where all nodes need the same user files).

## 7. Types of NAS

1. **Home/SOHO NAS**: 1-4 bays (Synology, QNAP) for backups and media.
2. **Enterprise NAS**: scale-up systems (NetApp, Dell EMC PowerScale) with high availability.
3. **Scale-out NAS**: clustered; add nodes for capacity and performance (Isilon, GlusterFS, CephFS).
4. **Software-defined NAS**: commodity hardware (TrueNAS, OpenMediaVault, Linux + NFS/Samba).
5. **Cloud NAS**: AWS EFS, Azure Files, Google Filestore.

## 8. NAS vs SAN vs DAS

| Feature | **DAS** | **NAS** | **SAN** |
|---|---|---|---|
| Access level | Block | **File** | Block |
| Connection | SATA/SAS/USB direct | Ethernet (TCP/IP) | Fibre Channel / iSCSI |
| Shared by many hosts | No | **Yes** | Yes |
| File system managed by | Host | **NAS** | Host |
| Cost | Low | Medium | High |
| Complexity | Low | Low-Medium | High |
| Typical use | Local disks | File sharing, home dirs, backup | Databases, VMs, high I/O |
| Performance | High (local) | Moderate | Very high |

## 9. Advantages

- Centralized, shared storage
- Simple to set up and administer
- Scalable (add disks or nodes)
- Built-in redundancy via RAID
- Snapshots, replication, backup, quotas
- Cross-platform access (Linux, Windows, macOS)
- Cheaper than SAN

## 10. Disadvantages

- Network-dependent: latency and bandwidth limit performance
- File-protocol overhead makes it slower than block storage for databases
- Single NAS can be a single point of failure unless clustered or HA
- Security depends on correct permissions and export configuration
- Not ideal for heavy random I/O workloads

## 11. Common Use Cases

- Shared home directories (HPC clusters, labs, universities)
- Centralized backups and archives
- Media storage and streaming
- Shared project and document repositories
- VM image storage (NFS datastores for VMware/KVM)
- Container persistent volumes (Kubernetes NFS PV)
- Log and data collection

## 12. Data Protection Features

- **RAID** (0/1/5/6/10): protects against disk failure
- **Snapshots**: point-in-time copies
- **Replication**: copy to another NAS or site
- **Backup**: rsync, tape, cloud sync
- **Quotas**: per-user or per-group limits
- **ACLs and permissions**: access control
- **Encryption**: at rest and in transit (Kerberos with NFSv4, SMB encryption)

## 13. Security Considerations

- Restrict exports to specific IPs or subnets.
- Avoid `no_root_squash` outside controlled labs, since remote root acts as root on the share.
- Use NFSv4 with Kerberos (`sec=krb5p`) where possible.
- Open only the required firewall ports.
- Keep the NAS OS patched and monitor access logs.

## 14. Building a Linux NAS (Lab)

```
Disks → RAID (mdadm) → LVM (VG/LV) → File system (ext4/XFS) → Mount → Export via NFS → Clients mount
```

### 14.1 NFS Server (CentOS/RHEL)

```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /nas/share
sudo chmod 777 /nas/share
echo "/nas/share 192.168.1.0/24(rw,sync,no_root_squash)" | sudo tee -a /etc/exports
sudo systemctl enable --now nfs-server
sudo exportfs -rav
sudo firewall-cmd --permanent --add-service={nfs,mountd,rpc-bind}
sudo firewall-cmd --reload
```

Replace `192.168.1.0/24` with your lab subnet.

### 14.2 NFS Client

```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nas
showmount -e <SERVER_IP>
sudo mount -t nfs <SERVER_IP>:/nas/share /mnt/nas
df -h /mnt/nas
touch /mnt/nas/test.txt
```

Expected output of `showmount -e`:

```
Export list for <SERVER_IP>:
/nas/share 192.168.1.0/24
```

### 14.3 Persistent Mount (Client)

```bash
echo "<SERVER_IP>:/nas/share /mnt/nas nfs defaults,_netdev 0 0" | sudo tee -a /etc/fstab
sudo mount -a
```

### 14.4 Ubuntu/Debian Equivalents

```bash
# Server
sudo apt install -y nfs-kernel-server
sudo systemctl enable --now nfs-server
# Client
sudo apt install -y nfs-common
```

### 14.5 Verification

```bash
# On server
sudo exportfs -v
# On client
df -h /mnt/nas
ls -l /mnt/nas
# Confirm file created on client appears on server
ls -l /nas/share
```

## 15. Troubleshooting

| Problem | Check / Fix |
|---|---|
| Mount hangs or times out | `rpcinfo -p <SERVER_IP>`; check firewall and `nfs-server` status |
| `access denied by server` | Verify client IP/subnet in `/etc/exports`; run `sudo exportfs -rav` |
| `No such file or directory` | Confirm the export path exists on the server |
| Permission denied on write | Check directory permissions and UID/GID match between server and client; check `root_squash` |
| Stuck mount | `sudo umount -f /mnt/nas` or `sudo umount -l /mnt/nas` |

```bash
sudo exportfs -v
sudo systemctl status nfs-server
rpcinfo -p <SERVER_IP>
```

## 16. Summary

> NAS is a dedicated file-level storage system connected to a network, allowing multiple clients to store and retrieve data using protocols such as NFS and SMB. It provides centralized, scalable, and easily managed storage with built-in redundancy, and is widely used for file sharing, backups, and shared home directories in clusters.
