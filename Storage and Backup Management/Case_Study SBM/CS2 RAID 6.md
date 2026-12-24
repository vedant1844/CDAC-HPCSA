# RAID 6 Lab: Create, Mount on /exam, Simulate 2-Disk Failure and Recovery

## Objective

1. Create a RAID 6 array using 4 hard disks.
2. Mount it on the `/exam` directory.
3. Simulate failure of 2 disks and check that data is still available.
4. Re-add both disks and verify the rebuild.

## Environment

| Item | Value |
|------|-------|
| OS | CentOS (Linux) |
| Run as | `neeraz` (normal user, using `sudo`) |
| Tool | `mdadm` |
| OS disk | `/dev/nvme0n1` (do not touch) |
| RAID member disks | `/dev/nvme0n2`, `/dev/nvme0n3`, `/dev/nvme0n4`, `/dev/nvme0n5` (20G each) |
| RAID device | `/dev/md6` |
| Mount point | `/exam` |

## Theory

- RAID 6 uses striping with **double distributed parity**.
- Minimum disks: **4**.
- Usable capacity: `(N - 2) x disk size`. With 4 x 20G, usable is about **40G (39.97 GiB)**.
- Fault tolerance: the array survives the failure of **any 2 disks**.

> **Note:** All commands below are run as `neeraz`. Commands that touch disks or system files use `sudo`.
> A redirect such as `>> /etc/fstab` runs as your user, not root, so `sudo echo ... >> file` fails.
> Use `| sudo tee -a file` instead.

---

## Step 1: Check Available Disks

```bash
lsblk
```

Expected: `nvme0n2` to `nvme0n5` listed as 20G disks with no partitions or mountpoints.

## Step 2: Install mdadm

```bash
sudo dnf install -y mdadm
```

## Step 3: Create the RAID 6 Array

```bash
sudo mdadm --create /dev/md6 --level=6 --raid-devices=4 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4 /dev/nvme0n5
cat /proc/mdstat
sudo mdadm --detail /dev/md6
```

Expected: `Raid Level : raid6`, `Raid Devices : 4`, `[4/4] [UUUU]` (initial sync may show progress first).

## Step 4: Format and Mount on /exam

```bash
sudo mkfs.ext4 /dev/md6
sudo mkdir -p /exam
sudo mount /dev/md6 /exam
df -h /exam
```

Expected: `/dev/md6` mounted on `/exam` with about 40G size.

## Step 5: Give neeraz Write Access and Write Test Data

```bash
sudo chown -R neeraz:neeraz /exam
echo "RAID6 exam data" > /exam/test.txt
dd if=/dev/urandom of=/exam/big.bin bs=1M count=50
md5sum /exam/big.bin | tee ~/big.md5
ls -l /exam
```

Expected: `big.bin` is 52428800 bytes, `test.txt` is 16 bytes, both owned by `neeraz`.

## Step 6: Make the Configuration Persistent

Run once only, to avoid duplicate lines.

```bash
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf
echo "UUID=$(sudo blkid -s UUID -o value /dev/md6) /exam ext4 defaults 0 0" | sudo tee -a /etc/fstab
```

---

## Step 7: Simulate Failure of 2 Disks

```bash
sudo mdadm /dev/md6 --fail /dev/nvme0n2
sudo mdadm /dev/md6 --fail /dev/nvme0n3
sudo mdadm --detail /dev/md6
cat /proc/mdstat
```

Expected:

- `State : clean, degraded`
- `Active Devices : 2`
- `Failed Devices : 2`
- `[4/2] [__UU]` in `/proc/mdstat`

## Step 8: Check That Data Is Still Available

```bash
ls -l /exam
cat /exam/test.txt
md5sum -c ~/big.md5
echo "written while degraded" > /exam/degraded.txt
```

Expected:

- `RAID6 exam data`
- `/exam/big.bin: OK`

**Result:** Data is still available and writable, because RAID 6 tolerates 2 disk failures.

---

## Step 9: Remove and Re-add Both Disks

```bash
sudo mdadm /dev/md6 --remove /dev/nvme0n2
sudo mdadm /dev/md6 --remove /dev/nvme0n3
sudo mdadm /dev/md6 --add /dev/nvme0n2
sudo mdadm /dev/md6 --add /dev/nvme0n3
watch -n 2 cat /proc/mdstat
```

Press `Ctrl+C` when recovery reaches 100%.

**Troubleshooting:** only if `--add` fails because the disk has an old superblock **and the disk is not listed in `mdadm --detail /dev/md6`**:

```bash
sudo mdadm --zero-superblock /dev/nvme0n2 /dev/nvme0n3
sudo mdadm /dev/md6 --add /dev/nvme0n2
sudo mdadm /dev/md6 --add /dev/nvme0n3
```

> **Warning:** Never run `--zero-superblock` on a disk that shows `active sync`. It wipes the RAID metadata.
> If you see `Device or resource busy`, the disk is already an active member and nothing needs fixing.

## Step 10: Verify After Rebuild

```bash
sudo mdadm --detail /dev/md6
lsblk
ls -l /exam
cat /exam/test.txt /exam/degraded.txt
md5sum -c ~/big.md5
```

Expected:

- `State : clean`
- `Active Devices : 4`
- `Failed Devices : 0`
- `[4/4] [UUUU]`
- All files intact, including `degraded.txt` written during the failure.

---

## Command Summary

| Task | Command |
|------|---------|
| Create array | `sudo mdadm --create /dev/md6 --level=6 --raid-devices=4 <disks>` |
| Show status | `cat /proc/mdstat` |
| Show details | `sudo mdadm --detail /dev/md6` |
| Fail a disk | `sudo mdadm /dev/md6 --fail <disk>` |
| Remove a disk | `sudo mdadm /dev/md6 --remove <disk>` |
| Add a disk | `sudo mdadm /dev/md6 --add <disk>` |
| Save config | `sudo mdadm --detail --scan \| sudo tee -a /etc/mdadm.conf` |
| Wipe old metadata (non-members only) | `sudo mdadm --zero-superblock <disk>` |

## Conclusion

A RAID 6 array was created on 4 disks and mounted on `/exam`. After failing 2 disks, the array stayed online in degraded state and all data remained readable and writable. After re-adding both disks, the array rebuilt to `[4/4] [UUUU]` with no data loss.
