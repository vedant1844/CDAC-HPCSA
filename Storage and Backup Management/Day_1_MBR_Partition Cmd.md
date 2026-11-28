# VM Hard Disk Setup

## Step 1: Add Hard Disk to the VM

Add a recommended hard disk of **20 GB** to the VM.

## Step 2: Power On the Machine

Power on the VM.

## Step 3: Verify the Disk

Open a terminal and run:

```bash
lsblk
```

The newly added 20 GB disk should appear in the output (e.g., `sdb` with size `20G`).

---

## MBR Partitioning (CentOS)

The new 20 GB disk is `/dev/nvme0n2` (confirmed with `lsblk`).

**Layout**

| Partition          | Type     | Size            |
|--------------------|----------|-----------------|
| `/dev/nvme0n2p1`   | Primary  | 5 GB            |
| `/dev/nvme0n2p2`   | Extended | Remaining space |
| `/dev/nvme0n2p5`   | Logical  | 10 GB           |
| `/dev/nvme0n2p6`   | Logical  | Remaining space |

### Interactive (fdisk)

```bash
sudo fdisk /dev/nvme0n2
```

Inside `fdisk`, enter:

```text
o            # new empty MBR (DOS) partition table
n            # new partition
p            # primary
1            # partition number
<Enter>      # default first sector
+5G          # size 5 GB

n            # new partition
e            # extended
2            # partition number
<Enter>      # default first sector
<Enter>      # default last sector (use all remaining space)

n            # new partition
l            # logical
<Enter>      # default first sector
+10G         # size 10 GB  -> /dev/nvme0n2p5

n            # new partition
l            # logical
<Enter>      # default first sector
<Enter>      # default last sector (remaining space) -> /dev/nvme0n2p6

p            # print table to verify
w            # write changes and exit
```

### Verify

```bash
sudo partprobe /dev/nvme0n2
lsblk /dev/nvme0n2
sudo fdisk -l /dev/nvme0n2
```

Expected `lsblk` output (approx.):

```text
NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n2       259:3    0   20G  0 disk
├─nvme0n2p1   259:4    0    5G  0 part
├─nvme0n2p2   259:5    0    1K  0 part
├─nvme0n2p5   259:6    0   10G  0 part
└─nvme0n2p6   259:7    0    5G  0 part
```
# Delete Partitions and Create 2 GB Primary (CentOS)

**Disk:** `/dev/nvme0n2` (20 GB)

> Warning: these steps destroy all data on `/dev/nvme0n2`. Confirm the disk with `lsblk` first.

## Step 1: Delete all existing partitions

### Interactive (delete one by one)

```bash
sudo fdisk /dev/nvme0n2
```

```text
d     # delete partition
6     # logical 2
d
5     # logical 1
d
2     # extended
d     # last remaining partition (1) is selected automatically
w     # write changes
```

### Or wipe the whole partition table at once

```bash
sudo fdisk /dev/nvme0n2 << 'FDISK'
o
w
FDISK
```

## Step 2: Create a 2 GB primary partition

```bash
sudo fdisk /dev/nvme0n2 << 'FDISK'
n
p
1

+2G
p
w
FDISK
```

```bash
sudo partprobe /dev/nvme0n2
lsblk /dev/nvme0n2
```

## Step 3: Check how many more primary partitions can be created

```bash
printf 'n\n' | sudo fdisk /dev/nvme0n2 | grep -A3 'Partition type'
```

Expected output:

```text
Partition type
   p   primary (1 primary, 0 extended, 3 free)
   e   extended (container for logical partitions)
```
