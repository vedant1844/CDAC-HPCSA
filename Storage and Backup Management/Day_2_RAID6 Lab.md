# RAID 6 Operation (mdadm) — Lab Documentation

## 1. Objective

Create a software RAID 6 array using four 20 GB disks with `mdadm`, verify its status, make it usable as a storage volume, and test recovery from a double disk failure.

**RAID 6 summary**

| Property | Value |
|---|---|
| Minimum disks | 4 |
| Disks used | 4 × 20 GB |
| Usable capacity | (N − 2) × disk size = 2 × 20 GB = **~40 GB** |
| Fault tolerance | Up to **2 disk failures** |
| Redundancy method | Double distributed parity (P + Q), striped across all disks |

---

## 2. Prerequisites

- A Linux VM (CentOS / RHEL family) with `mdadm` installed
- Root / `sudo` access
- 4 additional virtual disks of 20 GB each (in addition to the OS disk)

Install `mdadm` if it is missing:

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

> **Note:** `nvme0n2` to `nvme0n5` are the new, unused disks. Names may differ on your system — verify with `lsblk` before continuing. If these disks were used in an earlier RAID lab, remove that array first (see the cleanup section of the RAID 5 document).

---

## 5. Step 3 — Create the RAID 6 Array

```bash
sudo mdadm --create /dev/md2 --level=6 --raid-devices=4 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4 /dev/nvme0n5
```

| Option | Meaning |
|---|---|
| `--create /dev/md2` | Create a new RAID device named `/dev/md2` |
| `--level=6` | Use RAID level 6 |
| `--raid-devices=4` | Number of active disks in the array |
| `/dev/nvme0n2 ...` | Member disks |

**Expected output:**

```
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md2 started.
```

---

## 6. Step 4 — Check Array / Resync Status

```bash
cat /proc/mdstat
```

**Expected output (while building):**

```
Personalities : [raid6] [raid5] [raid4]
md2 : active raid6 nvme0n5[3] nvme0n4[2] nvme0n3[1] nvme0n2[0]
      41908224 blocks super 1.2 level 6, 512k chunk, algorithm 2 [4/4] [UUUU]
      [=>...................]  resync =  8.5% (1783296/20954112) finish=1.8min speed=177000K/sec
```

**Expected output (after completion):**

```
md2 : active raid6 nvme0n5[3] nvme0n4[2] nvme0n3[1] nvme0n2[0]
      41908224 blocks super 1.2 level 6, 512k chunk, algorithm 2 [4/4] [UUUU]
```

> `[UUUU]` = all 4 disks are Up. The array is usable while the initial resync runs.

Live monitoring:

```bash
watch -n 2 cat /proc/mdstat
```

Detailed information:

```bash
sudo mdadm --detail /dev/md2
```

Look for `Raid Level : raid6`, `Active Devices : 4` and `State : clean` (or `clean, resyncing` while building).

---

## 7. Step 5 — Format and Mount

```bash
sudo mkfs.ext4 /dev/md2
sudo mkdir -p /raid6-data
sudo mount /dev/md2 /raid6-data
df -h /raid6-data
```

**Expected output (approx.):**

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/md2         39G   24K   37G   1% /raid6-data
```

Create test data:

```bash
echo "RAID 6 test file" | sudo tee /raid6-data/test.txt
```

---

## 8. Step 6 — Make the Configuration Persistent

```bash
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf
echo '/dev/md2  /raid6-data  ext4  defaults  0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

> On Debian/Ubuntu the config file is `/etc/mdadm/mdadm.conf`.

---

## 9. Testing Fault Tolerance — Double Disk Failure

RAID 6 survives **two** simultaneous disk failures.

```bash
# Fail and remove two disks
sudo mdadm /dev/md2 --fail /dev/nvme0n3
sudo mdadm /dev/md2 --fail /dev/nvme0n4
sudo mdadm /dev/md2 --remove /dev/nvme0n3 /dev/nvme0n4

# Check degraded state: [4/2] [U__U]
cat /proc/mdstat

# Data is still accessible
cat /raid6-data/test.txt
```

**Expected output:**

```
RAID 6 test file
```

Recover by adding the disks back:

```bash
sudo mdadm /dev/md2 --add /dev/nvme0n3 /dev/nvme0n4
watch -n 2 cat /proc/mdstat
```

Wait until the status returns to `[4/4] [UUUU]`.

---

## 10. Cleanup (Remove the Array)

```bash
sudo umount /raid6-data
sudo mdadm --stop /dev/md2
sudo mdadm --zero-superblock /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4 /dev/nvme0n5
```

Remove the matching lines from `/etc/mdadm.conf` and `/etc/fstab`.

---

## 11. RAID 5 vs RAID 6

| Feature | RAID 5 | RAID 6 |
|---|---|---|
| Minimum disks | 3 | 4 |
| Parity | Single | Double |
| Disk failures tolerated | 1 | 2 |
| Usable capacity | (N − 1) disks | (N − 2) disks |
| Write performance | Good | Slightly slower (extra parity) |

---

## 12. Command Quick Reference

| Task | Command |
|---|---|
| List disks | `lsblk` |
| Create RAID 6 | `sudo mdadm --create /dev/md2 --level=6 --raid-devices=4 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4 /dev/nvme0n5` |
| Check status | `cat /proc/mdstat` |
| Array details | `sudo mdadm --detail /dev/md2` |
| Fail a disk | `sudo mdadm /dev/md2 --fail <disk>` |
| Remove a disk | `sudo mdadm /dev/md2 --remove <disk>` |
| Add a disk | `sudo mdadm /dev/md2 --add <disk>` |
| Stop array | `sudo mdadm --stop /dev/md2` |

---

## 13. Conclusion

A RAID 6 array (`/dev/md2`) was created from four 20 GB disks, providing ~40 GB of usable space with protection against up to two simultaneous disk failures through double distributed parity.
