# RAID 10 Operation (mdadm) — Lab Documentation

## 1. Objective

Create a software RAID 10 (striped mirrors) array using four 20 GB disks with `mdadm`, verify its status, make it usable as a storage volume, and test disk failure recovery.

**RAID 10 summary**

| Property | Value |
|---|---|
| Minimum disks | 4 |
| Disks used | 4 × 20 GB |
| Usable capacity | N / 2 × disk size = 2 × 20 GB = **~40 GB** |
| Fault tolerance | 1 disk per mirror pair (2 disks total, if from different pairs) |
| Redundancy method | Mirroring (RAID 1) + striping (RAID 0) |
| Performance | Excellent read and write |

---

## 2. Prerequisites

- A Linux VM (CentOS / RHEL family) with `mdadm` installed
- Root / `sudo` access
- 4 additional virtual disks of 20 GB each (in addition to the OS disk)

```bash
sudo dnf install -y mdadm
```

---

## 3. Step 1 — Add Disks to the VM

1. **Power off** the VM.
2. In the hypervisor settings, add **4 new virtual hard disks of 20 GB each**.
3. **Power on** the VM.

---

## 4. Step 2 — Confirm the New Disks

```bash
lsblk
```

**Expected output (example):**

```
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
nvme0n1     259:0    0   20G  0 disk
├─nvme0n1p1 259:1    0    1G  0 part /boot
└─nvme0n1p2 259:2    0   19G  0 part /
nvme0n2     259:3    0   20G  0 disk
nvme0n3     259:4    0   20G  0 disk
nvme0n4     259:5    0   20G  0 disk
nvme0n5     259:6    0   20G  0 disk
```

> **Note:** `nvme0n2` to `nvme0n5` are the new, unused disks. Names may differ on your system — verify with `lsblk` first. If these disks were used in an earlier RAID lab, stop that array and run `--zero-superblock` on them before continuing.

---

## 5. Step 3 — Create the RAID 10 Array

```bash
sudo mdadm --create /dev/md3 --level=10 --raid-devices=4 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4 /dev/nvme0n5
```

| Option | Meaning |
|---|---|
| `--create /dev/md3` | Create a new RAID device named `/dev/md3` |
| `--level=10` | Use RAID level 10 |
| `--raid-devices=4` | Number of active disks in the array |
| `/dev/nvme0n2 ...` | Member disks |

**Expected output:**

```
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md3 started.
```

> With the default layout (`near=2`), disks are paired in order: **(nvme0n2, nvme0n3)** and **(nvme0n4, nvme0n5)**. Each pair holds identical data, and data is striped across the two pairs.

---

## 6. Step 4 — Check Array / Resync Status

```bash
cat /proc/mdstat
```

**Expected output (while building):**

```
Personalities : [raid6] [raid5] [raid4] [raid10]
md3 : active raid10 nvme0n5[3] nvme0n4[2] nvme0n3[1] nvme0n2[0]
      41908224 blocks super 1.2 512K chunks 2 near-copies [4/4] [UUUU]
      [=>...................]  resync =  8.5% (3567616/41908224) finish=1.9min speed=335000K/sec
```

**Expected output (after completion):**

```
md3 : active raid10 nvme0n5[3] nvme0n4[2] nvme0n3[1] nvme0n2[0]
      41908224 blocks super 1.2 512K chunks 2 near-copies [4/4] [UUUU]
```

Live monitoring:

```bash
watch -n 2 cat /proc/mdstat
```

Detailed information:

```bash
sudo mdadm --detail /dev/md3
```

Look for `Raid Level : raid10`, `Layout : near=2`, `Active Devices : 4` and `State : clean`.

---

## 7. Step 5 — Format and Mount

```bash
sudo mkfs.ext4 /dev/md3
sudo mkdir -p /raid10-data
sudo mount /dev/md3 /raid10-data
df -h /raid10-data
```

**Expected output (approx.):**

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/md3         39G   24K   37G   1% /raid10-data
```

Create test data:

```bash
echo "RAID 10 test file" | sudo tee /raid10-data/test.txt
```

---

## 8. Step 6 — Make the Configuration Persistent

```bash
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf
echo '/dev/md3  /raid10-data  ext4  defaults  0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

> On Debian/Ubuntu the config file is `/etc/mdadm/mdadm.conf`.

---

## 9. Testing Fault Tolerance

RAID 10 survives one disk failure per mirror pair.

**Safe case — fail one disk from each pair:**

```bash
sudo mdadm /dev/md3 --fail /dev/nvme0n2
sudo mdadm /dev/md3 --fail /dev/nvme0n4
sudo mdadm /dev/md3 --remove /dev/nvme0n2 /dev/nvme0n4

# Degraded state: [4/2] [_U_U]
cat /proc/mdstat

# Data is still accessible
cat /raid10-data/test.txt
```

**Expected output:**

```
RAID 10 test file
```

> **Warning:** Failing **both disks of the same pair** (e.g. `nvme0n2` and `nvme0n3`) destroys the array — data is lost.

Recover by adding the disks back:

```bash
sudo mdadm /dev/md3 --add /dev/nvme0n2 /dev/nvme0n4
watch -n 2 cat /proc/mdstat
```

Wait until the status returns to `[4/4] [UUUU]`.

---

## 10. Cleanup (Remove the Array)

```bash
sudo umount /raid10-data
sudo mdadm --stop /dev/md3
sudo mdadm --zero-superblock /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4 /dev/nvme0n5
```

Remove the matching lines from `/etc/mdadm.conf` and `/etc/fstab`.

---

## 11. RAID Level Comparison

| Feature | RAID 1 | RAID 5 | RAID 6 | RAID 10 |
|---|---|---|---|---|
| Minimum disks | 2 | 3 | 4 | 4 |
| Usable capacity | 50% | (N − 1) disks | (N − 2) disks | 50% |
| Fault tolerance | N − 1 disks | 1 disk | 2 disks | 1 per mirror pair |
| Read performance | Good | Good | Good | Excellent |
| Write performance | Moderate | Moderate | Slower | Excellent |
| Rebuild speed | Fast | Slow | Slowest | Fast |

---

## 12. Command Quick Reference

| Task | Command |
|---|---|
| List disks | `lsblk` |
| Create RAID 10 | `sudo mdadm --create /dev/md3 --level=10 --raid-devices=4 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4 /dev/nvme0n5` |
| Check status | `cat /proc/mdstat` |
| Array details | `sudo mdadm --detail /dev/md3` |
| Fail a disk | `sudo mdadm /dev/md3 --fail <disk>` |
| Remove a disk | `sudo mdadm /dev/md3 --remove <disk>` |
| Add a disk | `sudo mdadm /dev/md3 --add <disk>` |
| Stop array | `sudo mdadm --stop /dev/md3` |

---

## 13. Conclusion

A RAID 10 array (`/dev/md3`) was created from four 20 GB disks, providing ~40 GB of usable space with high performance and protection against the failure of one disk in each mirror pair.
