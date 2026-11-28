# RAID 5 Operation (mdadm) — Lab Documentation

## 1. Objective

Create a software RAID 5 array using three 20 GB disks with `mdadm`, verify its status, and make it usable as a storage volume.

**RAID 5 summary**

| Property | Value |
|---|---|
| Minimum disks | 3 |
| Disks used | 3 × 20 GB |
| Usable capacity | (N − 1) × disk size = 2 × 20 GB = **~40 GB** |
| Fault tolerance | 1 disk failure |
| Redundancy method | Distributed parity (striped across all disks) |

---

## 2. Prerequisites

- A Linux VM (CentOS / RHEL family) with `mdadm` installed
- Root / `sudo` access
- 3 additional virtual disks of 20 GB each (in addition to the OS disk)

Install `mdadm` if it is missing:

```bash
sudo dnf install -y mdadm
```

---

## 3. Step 1 — Add Disks to the VM

1. **Power off** the VM.
2. In the hypervisor settings, add **3 new virtual hard disks of 20 GB each** (recommended size).
3. **Power on** the VM.

---

## 4. Step 2 — Confirm the New Disks

Open a terminal and run:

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
```

> **Note:** `nvme0n2`, `nvme0n3` and `nvme0n4` are the new, unused disks. Disk names may differ on your system — always verify with `lsblk` before continuing.

---

## 5. Step 3 — Create the RAID 5 Array

```bash
sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
```

| Option | Meaning |
|---|---|
| `--create /dev/md1` | Create a new RAID device named `/dev/md1` |
| `--level=5` | Use RAID level 5 |
| `--raid-devices=3` | Number of active disks in the array |
| `/dev/nvme0n2 ...` | Member disks |

**Expected output:**

```
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md1 started.
```

---

## 6. Step 4 — Check Array / Recovery Status

```bash
cat /proc/mdstat
```

**Expected output (while building):**

```
Personalities : [raid6] [raid5] [raid4]
md1 : active raid5 nvme0n4[3] nvme0n3[1] nvme0n2[0]
      41908224 blocks super 1.2 level 5, 512k chunk, algorithm 2 [3/3] [UUU]
      [=>...................]  recovery =  8.5% (1783296/20954112) finish=1.6min speed=191000K/sec
```

**Expected output (after completion):**

```
md1 : active raid5 nvme0n4[3] nvme0n3[1] nvme0n2[0]
      41908224 blocks super 1.2 level 5, 512k chunk, algorithm 2 [3/3] [UUU]
```

> `[UUU]` = all 3 disks are Up. An initial *recovery* (parity build) is normal for a new RAID 5 array — the array is usable during this time.

Live monitoring:

```bash
watch -n 2 cat /proc/mdstat
```

Detailed information:

```bash
sudo mdadm --detail /dev/md1
```

Look for `State : clean` (or `clean, resyncing` while building) and `Active Devices : 3`.

---

## 7. Step 5 — Format and Mount (Make It Usable)

```bash
sudo mkfs.ext4 /dev/md1
sudo mkdir -p /raid5-data
sudo mount /dev/md1 /raid5-data
df -h /raid5-data
```

**Expected output (approx.):**

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/md1         39G   24K   37G   1% /raid5-data
```

---

## 8. Step 6 — Make the Configuration Persistent

Save the array definition:

```bash
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf
```

Add the mount to `/etc/fstab`:

```bash
echo '/dev/md1  /raid5-data  ext4  defaults  0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

> On Debian/Ubuntu the config file is `/etc/mdadm/mdadm.conf`.

---

## 9. Testing Fault Tolerance (Optional)

Simulate a disk failure and recover:

```bash
# Mark a disk as failed and remove it
sudo mdadm /dev/md1 --fail /dev/nvme0n3
sudo mdadm /dev/md1 --remove /dev/nvme0n3

# Check degraded state: [3/2] [U_U]
cat /proc/mdstat

# Data is still accessible
ls /raid5-data

# Re-add the disk (or a replacement) and watch it rebuild
sudo mdadm /dev/md1 --add /dev/nvme0n3
watch -n 2 cat /proc/mdstat
```

---

## 10. Cleanup (Remove the Array)

```bash
sudo umount /raid5-data
sudo mdadm --stop /dev/md1
sudo mdadm --zero-superblock /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
```

Remove the matching lines from `/etc/mdadm.conf` and `/etc/fstab`.

---

## 11. Command Quick Reference

| Task | Command |
|---|---|
| List disks | `lsblk` |
| Create RAID 5 | `sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4` |
| Check status | `cat /proc/mdstat` |
| Array details | `sudo mdadm --detail /dev/md1` |
| Fail a disk | `sudo mdadm /dev/md1 --fail <disk>` |
| Remove a disk | `sudo mdadm /dev/md1 --remove <disk>` |
| Add a disk | `sudo mdadm /dev/md1 --add <disk>` |
| Stop array | `sudo mdadm --stop /dev/md1` |

---

## 12. Conclusion

A RAID 5 array (`/dev/md1`) was created from three 20 GB disks, providing ~40 GB of usable space with protection against a single disk failure through distributed parity.
