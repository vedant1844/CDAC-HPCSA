# Logical Volume Manager (LVM) in Detail

## 1. What is LVM?

LVM is a Linux storage abstraction layer that sits between physical disks and filesystems. Instead of formatting a partition directly, you pool disks together and carve out flexible, resizable "logical volumes" from the pool.

**Problem it solves:** Traditional partitions are fixed. If `/home` fills up, you must repartition, move data, or add a disk and mount it somewhere awkward. LVM lets you grow (or shrink) storage online, span multiple disks, and take snapshots.

## 2. The Three Layers

```
Physical disks/partitions   →   /dev/sdb, /dev/sdc
        ↓  pvcreate
Physical Volumes (PV)       →   LVM-initialized disks
        ↓  vgcreate
Volume Group (VG)           →   one big pool of storage
        ↓  lvcreate
Logical Volumes (LV)        →   /dev/vg_name/lv_name  (formatted + mounted)
```

| Component | Meaning | Analogy |
|---|---|---|
| **PV** | A disk or partition initialized for LVM | Bricks |
| **VG** | Pool made of one or more PVs | A pile of bricks |
| **LV** | Virtual "partition" carved from a VG | A wall built from the pile |
| **PE** (Physical Extent) | Smallest allocation unit in a PV (default 4 MiB) | One brick |
| **LE** (Logical Extent) | Same-sized unit seen by the LV; maps 1:1 to a PE | Brick position in the wall |

## 3. How It Works Internally

- Each PV is divided into fixed-size **Physical Extents (PEs)**.
- An LV is a list of **Logical Extents (LEs)**, each mapped to a PE somewhere in the VG.
- The mapping is handled by the kernel's **device-mapper** (`dm`) subsystem. LVs appear as `/dev/mapper/vg-lv` and `/dev/vg/lv`.
- Metadata (the PV/VG/LV layout) is stored in a header at the start of each PV, so the VG can be reassembled on any machine.

Because an LV is just a mapping table, it can span multiple disks, and extents can be added or moved without the filesystem noticing.

## 4. Complete Working Example

Assume two spare disks `/dev/sdb` and `/dev/sdc` (**this destroys any data on them**).

```bash
# 1. Create Physical Volumes
sudo pvcreate /dev/sdb /dev/sdc

# 2. Create a Volume Group
sudo vgcreate vg_data /dev/sdb /dev/sdc

# 3. Create a Logical Volume (10 GB)
sudo lvcreate -L 10G -n lv_app vg_data

# 4. Create a filesystem
sudo mkfs.ext4 /dev/vg_data/lv_app

# 5. Mount it
sudo mkdir -p /mnt/app
sudo mount /dev/vg_data/lv_app /mnt/app

# 6. Make it persistent
echo '/dev/vg_data/lv_app /mnt/app ext4 defaults 0 2' | sudo tee -a /etc/fstab
```

**Verify:**

```bash
sudo pvs      # summary of PVs
sudo vgs      # summary of VGs
sudo lvs      # summary of LVs
sudo pvdisplay; sudo vgdisplay; sudo lvdisplay   # detailed
df -h /mnt/app
```

Expected `lvs` output:

```
  LV     VG      Attr       LSize
  lv_app vg_data -wi-ao---- 10.00g
```

## 5. Extending a Logical Volume (the main benefit)

**Grow by 5 GB, online, no unmounting:**

```bash
sudo lvextend -L +5G -r /dev/vg_data/lv_app
```

`-r` resizes the filesystem too. Without it:

```bash
sudo lvextend -L +5G /dev/vg_data/lv_app
sudo resize2fs /dev/vg_data/lv_app          # ext4
# sudo xfs_growfs /mnt/app                  # XFS
```

**Use all remaining free space:**

```bash
sudo lvextend -l +100%FREE -r /dev/vg_data/lv_app
```

**Out of space in the VG? Add a new disk:**

```bash
sudo pvcreate /dev/sdd
sudo vgextend vg_data /dev/sdd
sudo lvextend -l +100%FREE -r /dev/vg_data/lv_app
```

## 6. Shrinking a Logical Volume

Only **ext4** can shrink (XFS cannot). The filesystem must be unmounted, and you must shrink the filesystem **before** the LV, or you will destroy data.

```bash
sudo umount /mnt/app
sudo e2fsck -f /dev/vg_data/lv_app
sudo lvreduce -L 6G -r /dev/vg_data/lv_app    # -r shrinks FS first, safely
sudo mount /dev/vg_data/lv_app /mnt/app
```

## 7. Snapshots

A snapshot is a point-in-time view using copy-on-write: only blocks changed afterward consume space.

```bash
# Create a 2 GB snapshot of lv_app
sudo lvcreate -L 2G -s -n lv_app_snap /dev/vg_data/lv_app

# Mount read-only to back up consistent data
sudo mkdir -p /mnt/snap
sudo mount -o ro /dev/vg_data/lv_app_snap /mnt/snap

# Restore (merge snapshot back into origin; origin must be unmounted)
sudo umount /mnt/app /mnt/snap
sudo lvconvert --merge /dev/vg_data/lv_app_snap

# Or discard it
sudo lvremove /dev/vg_data/lv_app_snap
```

**Warning:** if the snapshot's COW space (2 GB here) fills up, the snapshot becomes invalid.

## 8. Moving Data Between Disks (`pvmove`)

Replace a failing or old disk with zero downtime:

```bash
sudo pvcreate /dev/sdd
sudo vgextend vg_data /dev/sdd
sudo pvmove /dev/sdb               # migrate all extents off sdb
sudo vgreduce vg_data /dev/sdb     # remove sdb from the VG
sudo pvremove /dev/sdb
```

## 9. LV Types

| Type | Command | Behavior |
|---|---|---|
| **Linear** (default) | `lvcreate -L 10G` | Extents laid out sequentially across PVs |
| **Striped** | `lvcreate -L 10G -i 2 -I 64` | Data striped across PVs (like RAID 0), faster, no redundancy |
| **Mirrored** | `lvcreate -L 10G -m 1` | Copies on 2 PVs (like RAID 1) |
| **RAID** | `lvcreate --type raid5 -i 3 -L 10G` | LVM-managed RAID 1/5/6/10 via `md` |
| **Thin** | `lvcreate -T` | Over-provisioned pools, space allocated on write |
| **Cache** | `lvconvert --type cache` | Fast SSD caches a slow HDD LV |

## 10. Removing Everything (reverse order)

```bash
sudo umount /mnt/app
sudo lvremove /dev/vg_data/lv_app
sudo vgremove vg_data
sudo pvremove /dev/sdb /dev/sdc
```

Also remove the `/etc/fstab` line.

## 11. Command Cheat Sheet

| Task | PV | VG | LV |
|---|---|---|---|
| Create | `pvcreate` | `vgcreate` | `lvcreate` |
| List (short) | `pvs` | `vgs` | `lvs` |
| List (detail) | `pvdisplay` | `vgdisplay` | `lvdisplay` |
| Grow | | `vgextend` | `lvextend` |
| Shrink | | `vgreduce` | `lvreduce` |
| Remove | `pvremove` | `vgremove` | `lvremove` |
| Rename | | `vgrename` | `lvrename` |

## 12. Advantages vs Limitations

**Advantages**

- Resize volumes online (ext4/XFS grow)
- Span many disks as one volume
- Snapshots for backups
- Move data between disks live
- Easy thin provisioning and caching

**Limitations**

- Extra layer adds complexity and a small overhead
- No redundancy by default: if one PV in a linear VG dies, you can lose data across the LV (combine with RAID)
- XFS cannot shrink
- Snapshots degrade write performance and can overflow
- Recovery after metadata damage needs care (backups in `/etc/lvm/backup/`)

## 13. LVM vs RAID (common exam question)

| | LVM | RAID (mdadm) |
|---|---|---|
| Purpose | Flexibility and management | Performance and redundancy |
| Resizing | Easy | Hard |
| Redundancy | Only with mirror/raid LV types | Core feature |
| Snapshots | Yes | No |

They are often **combined**: RAID underneath for redundancy, LVM on top for flexibility (`/dev/md0` → `pvcreate /dev/md0` → VG → LVs).

## 14. Useful Troubleshooting Commands

```bash
sudo vgscan            # scan for VGs
sudo vgchange -ay      # activate all VGs
sudo lvmdiskscan       # list devices LVM can use
sudo vgcfgbackup       # back up metadata (stored in /etc/lvm/backup)
sudo vgcfgrestore vg_data   # restore metadata
```

## Quick Summary

**Disks → PV → VG → LV → filesystem → mount.** LVM's value is that once storage is in a VG, you can resize, move, snapshot, and mirror volumes without repartitioning or downtime.
