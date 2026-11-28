# RAID (Redundant Array of Independent Disks)

RAID combines multiple physical disks into one logical unit to get **performance**, **redundancy**, or both. **RAID is not a backup**: it protects against disk failure, not deletion, corruption, ransomware, or fire.

## Core Concepts

| Term | Meaning |
|---|---|
| **Striping** | Data is split into chunks (stripes) and spread across disks, which gives speed. |
| **Mirroring** | The same data is written to 2 or more disks, which gives redundancy. |
| **Parity** | Calculated data (XOR) that lets the array rebuild a lost disk's contents. |
| **Chunk/stripe size** | Size of each block written to one disk before moving to the next (typically 64K to 512K). |
| **Hot spare** | An idle disk that automatically replaces a failed one. |
| **Degraded** | The array is running with a failed disk, so it is slower and has no more protection. |
| **Rebuild/resync** | Reconstructing data onto a replacement disk. |

**Parity example (XOR):** if D1 = `1010` and D2 = `1100`, parity P = `0110`. If D1 is lost, D1 = D2 XOR P = `1010`.

## RAID Levels

### RAID 0 (Striping)
- **Min disks:** 2
- **Capacity:** N × disk size (100%)
- **Fault tolerance:** None. One disk failure loses everything.
- **Performance:** Best read and write.
- **Use:** Scratch space, caches, video editing, temp data.

### RAID 1 (Mirroring)
- **Min disks:** 2
- **Data Written On One Hard Disk is Written To Second Hard Disk**
- **If One Hard Disk Fails Then The Data is Accessed from the Second Disk**
- **Improves The Read Operation Speed**
- **Capacity:** 50% (size of one disk with 2 disks)
- **Fault tolerance:** Survives N−1 disk failures.
- **Performance:** Good reads (can read from either disk), writes at single-disk speed.
- **Use:** OS/boot drives, small critical databases.

### RAID 5 (Striping + Distributed Parity)
- **Min disks:** 3
- **Capacity:** (N−1) × disk size
- **Fault tolerance:** 1 disk (Supports Failure)
- **Performance:** Good reads, slower writes (the "write penalty" is 4 I/Os per write: read data, read parity, write data, write parity).
- **Weakness:** A long rebuild on large disks risks a second failure or an unrecoverable read error (URE).
- **Use:** File servers and general storage with small to medium disks.

### RAID 6 (Striping + Double Parity)
- **Min disks:** 4
- **Capacity:** (N−2) × disk size
- **Fault tolerance:** 2 disks
- **Performance:** Good reads, slowest writes (penalty of 6 I/Os).
- **Use:** Large arrays, archives, and big-capacity disks.

### RAID 10 (1+0: Mirror of Stripes)
- **Min disks:** 4 (even number)
- **Capacity:** 50%
- **Fault tolerance:** 1 disk per mirror pair (up to N/2 total, if no pair loses both disks).
- **Performance:** Excellent reads and writes, with fast rebuilds (only a copy).
- **Use:** Databases, VMs, high-I/O workloads.

### Other levels
- **RAID 01:** stripe of mirrors, less fault-tolerant than RAID 10. Rarely used.
- **RAID 50 / 60:** striped sets of RAID 5 or RAID 6 groups, used in large enterprise arrays.
- **RAID 2, 3, 4:** obsolete or niche. RAID 4 uses a dedicated parity disk, which becomes a bottleneck.

## Comparison Table

| Level | Min Disks | Usable Capacity | Fault Tolerance | Read | Write |
|---|---|---|---|---|---|
| 0 | 2 | 100% | 0 | ★★★★★ | ★★★★★ |
| 1 | 2 | 50% | N−1 | ★★★★ | ★★★ |
| 5 | 3 | (N−1)/N | 1 | ★★★★ | ★★ |
| 6 | 4 | (N−2)/N | 2 | ★★★★ | ★ |
| 10 | 4 | 50% | 1 per pair | ★★★★★ | ★★★★ |

## Hardware vs Software vs Firmware RAID

| Type | How it works | Pros | Cons |
|---|---|---|---|
| **Hardware RAID** | A dedicated controller card with its own CPU, cache and battery (BBU). | Offloads CPU, write-back cache, transparent to the OS. | Costly, tied to the controller vendor. |
| **Software RAID** | The OS manages it (Linux `mdadm`, LVM, Windows Storage Spaces, ZFS). | Free, portable, flexible. | Uses CPU, and the OS is involved in booting. |
| **Firmware/Fake RAID** | Motherboard chipset RAID (Intel RST) that still relies on a driver. | Cheap. | Neither the speed of hardware RAID nor the flexibility of software RAID. |

## Linux Software RAID with `mdadm` (Hands-on)

**Install:**
```bash
sudo apt update && sudo apt install -y mdadm
```

**Create RAID 1 (2 disks):**
```bash
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
```

**Create RAID 5 (3 disks + 1 hot spare):**
```bash
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 --spare-devices=1 /dev/sdb /dev/sdc /dev/sdd /dev/sde
```

**Create RAID 10 (4 disks):**
```bash
sudo mdadm --create /dev/md0 --level=10 --raid-devices=4 /dev/sd[b-e]
```

**Check status:**
```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

**Format, mount, persist:**
```bash
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /mnt/raid
sudo mount /dev/md0 /mnt/raid
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u
echo "UUID=$(sudo blkid -s UUID -o value /dev/md0) /mnt/raid ext4 defaults,nofail 0 0" | sudo tee -a /etc/fstab
```

**Simulate a failure and replace the disk:**
```bash
sudo mdadm /dev/md0 --fail /dev/sdc
sudo mdadm /dev/md0 --remove /dev/sdc
sudo mdadm /dev/md0 --add /dev/sdf
watch cat /proc/mdstat        # watch the rebuild
```

**Grow an array (add a disk to RAID 5):**
```bash
sudo mdadm --add /dev/md0 /dev/sdg
sudo mdadm --grow /dev/md0 --raid-devices=4
sudo resize2fs /dev/md0
```

**Stop and destroy the array:**
```bash
sudo umount /mnt/raid
sudo mdadm --stop /dev/md0
sudo mdadm --zero-superblock /dev/sdb /dev/sdc
```

**Expected `/proc/mdstat` output (healthy RAID 1):**
```
md0 : active raid1 sdc[1] sdb[0]
      10476544 blocks super 1.2 [2/2] [UU]
```
`[UU]` means both disks are up. `[U_]` means degraded.

## Key Practical Points

1. **Use identical disks.** The array uses the smallest disk's size for every member.
2. **Write penalty:** RAID 5 and 6 pay extra I/O per write for the parity update.
3. **Rebuild risk:** big disks (8 TB+) in RAID 5 are risky, so prefer RAID 6 or RAID 10.
4. **Monitor:** `mdadm --monitor`, SMART (`smartctl -a /dev/sdX`), and email alerts.
5. **Always keep backups** (3-2-1 rule), because RAID does not protect against accidental `rm -rf`.
6. **Test restores and rebuilds** before going to production.

## Quick Selection Guide

- **Speed only, no important data** → RAID 0
- **Simple redundancy (OS disk)** → RAID 1
- **Balance of capacity and safety** → RAID 5
- **Large disks, high safety** → RAID 6
- **Databases / VMs / best performance + safety** → RAID 10
