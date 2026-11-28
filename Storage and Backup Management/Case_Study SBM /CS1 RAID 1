# Case Study 1: RAID 1 Array with a Hot Spare on `/data`

## 1. Objective

Configure a VM with **3 hard disks** and:

1. Create a **RAID 1** (mirror) array using **2 disks**.
2. Add the **3rd disk as a spare** disk.
3. Format the array and **mount it on `/data`**.
4. Make the mount persistent and verify automatic failover to the spare.

---

## 2. Concepts

| Term | Meaning |
|------|---------|
| **RAID 1** | Mirroring. Identical data is written to both disks. Survives failure of one disk. |
| **Usable capacity** | Equal to the size of the smallest member disk (not the sum). |
| **Spare disk** | An idle disk attached to the array. When an active member fails, `mdadm` automatically rebuilds onto the spare. |
| **mdadm** | Linux utility to create and manage software RAID (`/dev/mdX`). |

### Architecture

```
            /data  (ext4/xfs mount point)
               |
           /dev/md0   (RAID 1)
          /          \
   /dev/sdb         /dev/sdc        <- active mirror members
                         
   /dev/sdd                         <- hot spare (idle until a failure)
```

> **Note:** Disk names depend on your VM. Use `lsblk` to confirm. On NVMe VMs the names will be `/dev/nvme0n2`, `/dev/nvme0n3`, `/dev/nvme0n4`. Replace `sdb/sdc/sdd` below accordingly.

---

## 3. Environment

| Item | Value |
|------|-------|
| OS | CentOS / RHEL-family Linux (commands also work on Ubuntu with `apt`) |
| Disks | 3 additional disks (e.g. 20 GB each) |
| Array device | `/dev/md0` |
| Mount point | `/data` |
| Filesystem | ext4 |
| Privileges | root (`sudo -i`) |

---

## 4. Procedure

### Step 1: Verify the disks

```bash
lsblk
```

Expected output (example):

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   30G  0 disk
├─sda1   8:1    0    1G  0 part /boot
└─sda2   8:2    0   29G  0 part /
sdb      8:16   0   20G  0 disk
sdc      8:32   0   20G  0 disk
sdd      8:48   0   20G  0 disk
```

`sdb`, `sdc`, `sdd` are the three unused disks.

### Step 2: Install mdadm

```bash
# CentOS / RHEL / Rocky / Alma
sudo yum install -y mdadm

# Ubuntu / Debian (alternative)
# sudo apt update && sudo apt install -y mdadm
```

Verify:

```bash
mdadm --version
```

### Step 3: (Optional) Wipe old metadata

Only needed if the disks were used before.

```bash
sudo mdadm --zero-superblock /dev/sdb /dev/sdc /dev/sdd
sudo wipefs -a /dev/sdb /dev/sdc /dev/sdd
```

### Step 4: Create the RAID 1 array with 1 spare

```bash
sudo mdadm --create /dev/md0 \
  --level=1 \
  --raid-devices=2 \
  --spare-devices=1 \
  /dev/sdb /dev/sdc /dev/sdd
```

When prompted `Continue creating array? (y/n)`, type `y`.

Expected output:

```
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md0 started.
```

**Option explanation**

| Option | Purpose |
|--------|---------|
| `--create /dev/md0` | Create new array device |
| `--level=1` | RAID 1 (mirror) |
| `--raid-devices=2` | Number of active disks |
| `--spare-devices=1` | Number of spare disks |
| `/dev/sdb /dev/sdc /dev/sdd` | First 2 become active, the last becomes the spare |

### Step 5: Verify the array and spare

```bash
cat /proc/mdstat
```

Expected output (during initial sync):

```
Personalities : [raid1]
md0 : active raid1 sdd[2](S) sdc[1] sdb[0]
      20955136 blocks super 1.2 [2/2] [UU]
      [=>...................]  resync =  8.5% (1782784/20955136) finish=1.6min speed=198087K/sec
```

`(S)` next to `sdd` confirms it is the **spare**. `[UU]` means both active disks are up.

Detailed view:

```bash
sudo mdadm --detail /dev/md0
```

Key lines to look for:

```
     Raid Level : raid1
   Raid Devices : 2
  Total Devices : 3
 Active Devices : 2
Working Devices : 3
 Failed Devices : 0
  Spare Devices : 1

    Number   Major   Minor   RaidDevice State
       0       8       16        0      active sync   /dev/sdb
       1       8       32        1      active sync   /dev/sdc

       2       8       48        -      spare   /dev/sdd
```

### Step 6: Create the filesystem

```bash
sudo mkfs.ext4 /dev/md0
```

### Step 7: Create the mount point and mount

```bash
sudo mkdir -p /data
sudo mount /dev/md0 /data
```

Verify:

```bash
df -hT /data
```

Expected output:

```
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/md0       ext4   20G   24K   19G   1% /data
```

### Step 8: Save the RAID configuration

```bash
# CentOS / RHEL
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf

# Ubuntu / Debian
# sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
# sudo update-initramfs -u
```

Rebuild the initramfs on CentOS/RHEL so the array assembles at boot:

```bash
sudo dracut -f
```

### Step 9: Make the mount persistent (`/etc/fstab`)

Get the UUID:

```bash
sudo blkid /dev/md0
```

Example output:

```
/dev/md0: UUID="3f2a9c1e-8b7d-4e55-9a10-6c2d4f8e1b77" TYPE="ext4"
```

Add to `/etc/fstab`:

```bash
echo 'UUID=3f2a9c1e-8b7d-4e55-9a10-6c2d4f8e1b77  /data  ext4  defaults,nofail  0  0' | sudo tee -a /etc/fstab
```

> Replace the UUID with the one from your own `blkid` output.

Test the entry without rebooting:

```bash
sudo umount /data
sudo mount -a
df -hT /data
```

If there is no error and `/data` is mounted, the entry is correct.

### Step 10: Write test data

```bash
echo "RAID 1 test file" | sudo tee /data/test.txt
cat /data/test.txt
```

---

## 5. Failover Test (Spare Takes Over)

### 5.1 Simulate a disk failure

```bash
sudo mdadm /dev/md0 --fail /dev/sdb
```

Expected output:

```
mdadm: set /dev/sdb faulty in /dev/md0
```

### 5.2 Watch the spare rebuild

```bash
cat /proc/mdstat
```

Expected output:

```
md0 : active raid1 sdd[2] sdc[1] sdb[0](F)
      20955136 blocks super 1.2 [2/1] [_U]
      [====>................]  recovery = 23.4% (4905984/20955136) finish=1.2min
```

After recovery completes:

```
md0 : active raid1 sdd[2] sdc[1] sdb[0](F)
      20955136 blocks super 1.2 [2/2] [UU]
```

`sdd` is now an active member, and `sdb` is marked `(F)` (failed).

### 5.3 Verify data is intact

```bash
cat /data/test.txt
```

Expected output:

```
RAID 1 test file
```

### 5.4 Remove the failed disk and add a replacement spare

```bash
sudo mdadm /dev/md0 --remove /dev/sdb
sudo mdadm /dev/md0 --add /dev/sdb
```

`sdb` is re-added and becomes the new **spare**.

Final check:

```bash
sudo mdadm --detail /dev/md0
```

Expected: 2 active sync disks (`sdc`, `sdd`) and 1 spare (`sdb`).

---

## 6. Verification Checklist

| Check | Command | Expected |
|-------|---------|----------|
| 3 disks present | `lsblk` | `sdb`, `sdc`, `sdd` visible |
| Array active | `cat /proc/mdstat` | `md0 : active raid1`, `[UU]` |
| Spare present | `mdadm --detail /dev/md0` | `Spare Devices : 1` |
| Mounted | `df -hT /data` | `/dev/md0` on `/data` |
| Persistent | `grep data /etc/fstab` | UUID entry present |
| Config saved | `cat /etc/mdadm.conf` | `ARRAY /dev/md0 ...` |

---

## 7. Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `mdadm: device /dev/sdb busy` | Disk is mounted or part of another array | `umount` it, or `mdadm --stop /dev/mdX` |
| Array shows as `/dev/md127` after reboot | Config not saved | Redo Step 8, then `dracut -f` |
| `mdadm: command not found` | Package not installed | Redo Step 2 |
| Boot hangs on a bad fstab entry | Wrong UUID | Boot rescue mode, fix `/etc/fstab`; keep `nofail` option |
| Spare not shown | Wrong `--spare-devices` count | Recreate array, or `mdadm /dev/md0 --add /dev/sdd` |

---

## 8. Cleanup (Optional)

To tear down the array after the lab:

```bash
sudo umount /data
sudo mdadm --stop /dev/md0
sudo mdadm --zero-superblock /dev/sdb /dev/sdc /dev/sdd
sudo sed -i '/\/data/d' /etc/fstab
sudo sed -i '/md0/d' /etc/mdadm.conf
```

---

## 9. Command Summary (Quick Run)

```bash
sudo yum install -y mdadm
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 --spare-devices=1 /dev/sdb /dev/sdc /dev/sdd
cat /proc/mdstat
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /data
sudo mount /dev/md0 /data
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm.conf
sudo dracut -f
UUID=$(sudo blkid -s UUID -o value /dev/md0)
echo "UUID=$UUID  /data  ext4  defaults,nofail  0  0" | sudo tee -a /etc/fstab
sudo mount -a && df -hT /data
```

---

## 10. Conclusion

A RAID 1 array (`/dev/md0`) was built from two disks with a third disk configured as a hot spare, mounted at `/data`, and made persistent across reboots. The failover test confirmed that when one mirror member fails, the spare is automatically promoted and rebuilt with no data loss, keeping the array redundant.
