# RAID Lab Manual

## RAID Operations

### 1) RAID 1 (Mirroring)

**Platform:** CentOS

**Prerequisite:** Add 2 hard disks (NVMe recommended), 20 GB each, to the VM.

### Commands

```bash
# Check mdadm help and current RAID status
mdadm -h
cat /proc/mdstat

# List block devices (confirm the two new disks, e.g. nvme0n2 and nvme0n3)
lsblk

# Create the RAID 1 array
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/nvme0n2 /dev/nvme0n3

# Verify the array appears
lsblk

# Format the array
sudo mkfs.ext4 /dev/md0

# Create mount point and mount
sudo mkdir /raid-data
sudo mount -t auto /dev/md0 /raid-data/

# Copy test files into the array
cd /raid-data/
sudo cp /etc/fstab .
sudo cp /etc/hosts .
ls

# Check array sync status
cat /proc/mdstat
```

### Expected Output

`cat /proc/mdstat` after creation:

```
Personalities : [raid1]
md0 : active raid1 nvme0n3[1] nvme0n2[0]
      20954112 blocks super 1.2 [2/2] [UU]
```

`[UU]` means both disks are healthy. During initial sync you will see a `resync = xx%` progress line.

### Notes / Corrections

- `cat /proc/mdadm` does not exist. The correct file is **`/proc/mdstat`**.
- `/etc/inittab` does not exist on CentOS 7 and later (systemd replaced it), so `sudo cp /etc/inittab .` fails with "No such file or directory". It is removed above. Use `/etc/hosts` or any other file instead.
- Device names (`nvme0n2`, `nvme0n3`) depend on your VM. Confirm them with `lsblk` before running `mdadm --create`.

---

### 2) Fail the RAID 1 (Simulate Disk Failure)

**Steps:**

1. Power off the VM.
2. Remove the **1st 20 GB hard disk** from the VM settings.
3. Power the VM on again.
4. Run the commands below.

```bash
# Check array state after reboot
cat /proc/mdstat
lsblk

# Mount the array and verify the data survived
sudo mount -t auto /dev/md0 /raid-data
cd /raid-data
ls
```

### Expected Output

`cat /proc/mdstat` shows the array running with one disk (degraded):

```
Personalities : [raid1]
md0 : active raid1 nvme0n2[1]
      20954112 blocks super 1.2 [2/1] [_U]
```

`[_U]` means one of the two mirrors is missing. `ls` in `/raid-data` should still show `fstab`, `hosts` and any other files you copied, which proves RAID 1 kept the data.

### Notes / Troubleshooting

- After a reboot the array may be renamed to `/dev/md127`. If `mount /dev/md0` fails with "special device does not exist", check `cat /proc/mdstat` and mount the name shown:
  ```bash
  sudo mount -t auto /dev/md127 /raid-data
  ```
- If the array shows `inactive`, force it to start degraded:
  ```bash
  sudo mdadm --run /dev/md127
  ```
- For full details of the degraded array:
  ```bash
  sudo mdadm --detail /dev/md127
  ```
- Disk names can shift after removing a disk. Confirm the remaining disk with `lsblk`.

---

### 3) Recover the RAID 1 (Add a New Disk)

**Steps:**

1. Add a **new 20 GB hard disk** (same size or larger than the failed one) to the VM.
2. Power the VM on.
3. Run the commands below.

```bash
# Confirm the new disk name (e.g. nvme0n2 or nvme0n3) and array state
lsblk
cat /proc/mdstat

# Add the new disk to the array
sudo mdadm --manage /dev/md0 --add /dev/nvme0n2

# Watch the rebuild
cat /proc/mdstat

# Optional: live view, refresh every 2 seconds (Ctrl+C to exit)
watch -n 2 cat /proc/mdstat

# Confirm both disks are active
sudo mdadm --detail /dev/md0
```

> If the array is named `/dev/md127` after the reboot, use `/dev/md127` in place of `/dev/md0` in every command above.

### Expected Output

While rebuilding:

```
md0 : active raid1 nvme0n2[2] nvme0n3[1]
      20954112 blocks super 1.2 [2/1] [_U]
      [====>................]  recovery = 24.5% (5135360/20954112) finish=1.2min speed=215000K/sec
```

After the rebuild completes:

```
md0 : active raid1 nvme0n2[2] nvme0n3[1]
      20954112 blocks super 1.2 [2/2] [UU]
```

`[UU]` means both mirrors are healthy again.

### Notes / Corrections

- **`--re-add` is the wrong option for a brand-new disk.** It only works for a disk that was previously a member of this array (the same disk, put back). A new blank disk has no RAID metadata, so `--re-add` fails. Use **`--add`** directly (the command in your history at step 539).
- The new disk name may differ from the one you removed. Always check `lsblk` first, then use the name shown.
- The new disk must be at least as large as the surviving disk, or `--add` will fail.
