# LVM RAID: RAID 1 and RAID 5 Using `lvcreate`

LVM can create RAID logical volumes directly, without `mdadm`. Redundancy is handled by LVM's own RAID layer (built on the kernel `dm-raid` / MD code), so every disk used must be a Physical Volume (PV) inside the same Volume Group (VG).

| RAID level | Min. disks in VG | Key option | Fault tolerance | Usable capacity |
|---|---|---|---|---|
| RAID 1 | 2 | `-m1` (1 mirror copy) | 1 disk | Size of one disk |
| RAID 5 | 3 | `-i 2` (default = PVs - 1) | 1 disk | (N - 1) x disk size |

---

## 0. Prerequisites

Check available disks (replace the device names below with yours):

```bash
lsblk
```

Install LVM tools if missing:

```bash
# CentOS / RHEL
sudo dnf install -y lvm2
# Ubuntu / Debian
sudo apt install -y lvm2
```

Example disks used in this document: `/dev/nvme0n2`, `/dev/nvme0n3`, `/dev/nvme0n4`.

---

## 1. Create a RAID 1 Array in LVM

**Requirement:** 2 hard disks in the volume group.

### 1.1 Create PVs and the VG

```bash
sudo pvcreate /dev/nvme0n2 /dev/nvme0n3
sudo vgcreate vg0 /dev/nvme0n2 /dev/nvme0n3
```

### 1.2 Create the RAID 1 logical volume

```bash
sudo lvcreate --type raid1 -m1 -L 10G -n lv_raid1 vg0
```

| Option | Meaning |
|---|---|
| `--type raid1` | Create a RAID 1 (mirror) logical volume |
| `-m1` | Keep 1 extra copy of the data (2 copies total, needs 2 PVs) |
| `-L 10G` | Logical volume size = 10 GiB |
| `-n lv_raid1` | Name of the LV |
| `vg0` | Volume group to create it in |

> The whiteboard writes `-L +10G`. The `+` (relative size) is meant for `lvextend`; for `lvcreate` use plain `-L 10G`.

### 1.3 Format and mount

```bash
sudo mkfs.ext4 /dev/vg0/lv_raid1
sudo mkdir -p /raid1-data
sudo mount /dev/vg0/lv_raid1 /raid1-data
df -h /raid1-data
```

### 1.4 Verify

```bash
sudo lvs -a -o +devices vg0
```

Expected output (sizes/devices vary):

```
LV                  VG  Attr       LSize  Cpy%Sync Devices
lv_raid1            vg0 rwi-aor--- 10.00g 100.00   lv_raid1_rimage_0(0),lv_raid1_rimage_1(0)
[lv_raid1_rimage_0] vg0 iwi-aor--- 10.00g          /dev/nvme0n2(1)
[lv_raid1_rimage_1] vg0 iwi-aor--- 10.00g          /dev/nvme0n3(1)
[lv_raid1_rmeta_0]  vg0 ewi-aor---  4.00m          /dev/nvme0n2(0)
[lv_raid1_rmeta_1]  vg0 ewi-aor---  4.00m          /dev/nvme0n3(0)
```

`Cpy%Sync` must reach `100.00` (initial mirror sync complete).

---

## 2. Create a RAID 5 Volume in LVM

**Requirement:** 3 hard disks in the volume group.

### 2.1 Create PVs and the VG

```bash
sudo pvcreate /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
sudo vgcreate vg0 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
```

> If `vg0` already exists from Section 1, add the third disk instead:
> ```bash
> sudo pvcreate /dev/nvme0n4
> sudo vgextend vg0 /dev/nvme0n4
> ```

### 2.2 Create the RAID 5 logical volume

```bash
sudo lvcreate --type raid5 -i 2 -L 10G -n lv_raid5 vg0
```

| Option | Meaning |
|---|---|
| `--type raid5` | Create a RAID 5 (striping with distributed parity) LV |
| `-i 2` | Number of data stripes (3 disks = 2 data + 1 parity). Optional; LVM defaults to this with 3 PVs |
| `-L 10G` | Usable size = 10 GiB (about 5 GiB data + 5 GiB parity-share per disk) |
| `-n lv_raid5` | Name of the LV |
| `vg0` | Volume group |

### 2.3 Format and mount

```bash
sudo mkfs.ext4 /dev/vg0/lv_raid5
sudo mkdir -p /raid5-data
sudo mount /dev/vg0/lv_raid5 /raid5-data
df -h /raid5-data
```

### 2.4 Verify

```bash
sudo lvs -a -o +devices vg0
```

Expected: `lv_raid5` with attr `rwi-aor---`, `Cpy%Sync` reaching `100.00`, and `rimage_0/1/2` + `rmeta_0/1/2` sub-LVs spread across the three PVs.

---

## 3. Persist Across Reboots

```bash
echo '/dev/vg0/lv_raid1 /raid1-data ext4 defaults 0 0' | sudo tee -a /etc/fstab
echo '/dev/vg0/lv_raid5 /raid5-data ext4 defaults 0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

---

## 4. Optional: Failure Test

```bash
# Check sync / health
sudo lvs -a -o name,copy_percent,health_status,devices vg0

# Repair after replacing a failed disk (replace /dev/nvme0n5 with the new disk)
sudo pvcreate /dev/nvme0n5
sudo vgextend vg0 /dev/nvme0n5
sudo lvconvert --repair vg0/lv_raid1
```

---

## 5. Cleanup

```bash
sudo umount /raid1-data /raid5-data
sudo lvremove -y vg0/lv_raid1 vg0/lv_raid5
sudo vgremove vg0
sudo pvremove /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
```

Also remove the two lines added to `/etc/fstab`.

---

## Quick Reference

```bash
# RAID 1 (2 disks)
sudo lvcreate --type raid1 -m1 -L 10G -n lv_raid1 vg0

# RAID 5 (3 disks)
sudo lvcreate --type raid5 -i 2 -L 10G -n lv_raid5 vg0
```
