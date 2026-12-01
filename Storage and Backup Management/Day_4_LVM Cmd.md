# LVM Lab: Logical Volume Management

## Objective

Create physical volumes, a volume group and logical volumes; format and mount them; extend and reduce them; and add a new disk to the volume group.

## Environment

| Item | Value |
|---|---|
| Disks used initially | `/dev/nvme0n2`, `/dev/nvme0n3` (20 GB each) |
| Disk added later | `/dev/nvme0n4` |
| Volume group | `vg0` |
| Logical volumes | `lv0` (10 GB), `lv1` (5 GB) |
| Filesystem | ext4 |
| Mount points | `/lv0-data`, `/lv1-data` |

---

## 1. Inspect the current LVM state

```bash
sudo pvs
sudo pvdisplay
sudo vgs
sudo vgdisplay
sudo lvs
sudo lvdisplay
```

> Note: the command is `pvdisplay` (not `pvsdisplay`). On a fresh system these show nothing.

## 2. Create Physical Volumes

```bash
sudo pvcreate /dev/nvme0n2 /dev/nvme0n3
sudo pvs
```

Expected output:

```
  PV             VG Fmt  Attr PSize   PFree
  /dev/nvme0n2      lvm2 ---  <20.00g <20.00g
  /dev/nvme0n3      lvm2 ---  <20.00g <20.00g
```

## 3. Create the Volume Group

```bash
sudo vgcreate vg0 /dev/nvme0n2 /dev/nvme0n3
sudo vgs
```

> The VG name comes first, then the PVs. `vgcreate /dev/nvme0n2 /dev/nvme0n3` without a name fails.

Expected output:

```
  VG  #PV #LV #SN Attr   VSize   VFree
  vg0   2   0   0 wz--n- <39.99g <39.99g
```

## 4. Create Logical Volumes

```bash
sudo lvcreate -L 10G -n lv0 vg0
sudo lvs
sudo lvcreate -L 5G -n lv1 vg0
sudo lvs
sudo vgs
```

Expected output (`lvs`):

```
  LV   VG  Attr       LSize
  lv0  vg0 -wi-a----- 10.00g
  lv1  vg0 -wi-a----- 5.00g
```

## 5. Format the Logical Volumes

```bash
sudo mkfs.ext4 /dev/vg0/lv0
sudo mkfs.ext4 /dev/vg0/lv1
```

## 6. Create Mount Points and Mount

```bash
sudo mkdir /lv0-data
sudo mkdir /lv1-data

sudo mount -t auto /dev/vg0/lv0 /lv0-data
sudo mount -t auto /dev/vg0/lv1 /lv1-data
```

## 7. Copy Test Data

The last argument of `cp` is the destination, so the mount point must be given.

```bash
sudo cp /etc/fstab /etc/hosts /etc/passwd /lv0-data
ls /lv0-data

sudo cp /etc/fstab /etc/hosts /etc/passwd /lv1-data
ls /lv1-data
```

> `/etc/inittab` does not exist on modern CentOS/Ubuntu (systemd), so `/etc/fstab` is used instead.

Expected output:

```
fstab  hosts  lost+found  passwd
```

## 8. Verify Mounts

```bash
df -khT | grep vg
```

Expected output:

```
/dev/mapper/vg0-lv0 ext4  9.8G   24K  9.3G   1% /lv0-data
/dev/mapper/vg0-lv1 ext4  4.9G   24K  4.6G   1% /lv1-data
```

---

## 9. Extend lv0 by 10 GB (online)

```bash
sudo lvextend -L +10G /dev/vg0/lv0
sudo resize2fs /dev/vg0/lv0
df -khT | grep vg
```

`lv0` is now 20 GB.

## 10. Extend lv1 using the remaining free space

```bash
sudo lvextend -L +14.99G /dev/vg0/lv1
sudo lvs
sudo resize2fs /dev/vg0/lv1
df -khT | grep vg
```

> Safer alternative that uses exactly all free extents without guessing the size: `sudo lvextend -l +100%FREE /dev/vg0/lv1`

`lv1` is now about 20 GB and the VG is full (`vgs` shows VFree 0).

---

## 11. Reduce lv0 from 20 GB to 10 GB (offline)

Shrinking an ext4 filesystem must be done unmounted. **Shrink the filesystem first, then the LV**, otherwise data is destroyed.

```bash
sudo umount /lv0-data
sudo e2fsck -f /dev/vg0/lv0
sudo resize2fs /dev/vg0/lv0 10G
sudo lvreduce -L 10G /dev/vg0/lv0
sudo vgs
```

When prompted `Do you really want to reduce vg0/lv0? [y/n]`, type `y`.

> `resize2fs /dev/vg0/lv0` without a size does nothing here, since the filesystem already fills the LV. The size `10G` is required for shrinking.
> One-step alternative: `sudo lvreduce -r -L 10G /dev/vg0/lv0` (runs fsck and resize2fs for you).

Remount and verify the data survived:

```bash
sudo mount -t auto /dev/vg0/lv0 /lv0-data/
ls /lv0-data/
```

Expected output:

```
fstab  hosts  lost+found  passwd
```

## 12. Give the freed space to lv1

```bash
sudo lvextend -l +100%FREE /dev/vg0/lv1
sudo resize2fs /dev/vg0/lv1
sudo vgs
```

> `-L +10G` can fail by a few MB because the freed space is slightly under 10 GB; `-l +100%FREE` avoids that.

```bash
df -khT | grep vg
lsblk
```

---

## 13. Add a new disk to the Volume Group

```bash
sudo pvcreate /dev/nvme0n4
sudo vgextend vg0 /dev/nvme0n4
sudo vgs
```

Expected output:

```
  VG  #PV #LV #SN Attr   VSize   VFree
  vg0   3   2   0 wz--n- <59.99g <29.99g
```

`vg0` has grown by 20 GB and is ready for further `lvextend` operations.

---

## Command Summary

| Task | Command |
|---|---|
| Create PV | `pvcreate <disk>` |
| Create VG | `vgcreate <vgname> <disks>` |
| Create LV | `lvcreate -L <size> -n <name> <vg>` |
| Format | `mkfs.ext4 /dev/<vg>/<lv>` |
| Extend LV | `lvextend -L +<size> /dev/<vg>/<lv>` then `resize2fs` |
| Reduce LV | `umount`, `e2fsck -f`, `resize2fs <lv> <size>`, `lvreduce -L <size>` |
| Extend VG | `vgextend <vg> <disk>` |
| Inspect | `pvs`/`vgs`/`lvs`, `pvdisplay`/`vgdisplay`/`lvdisplay`, `lsblk`, `df -khT` |

## Corrections to the original command history

| Original | Problem | Fix |
|---|---|---|
| `pvsdisplay` | No such command | `pvdisplay` |
| `vgcreate /examples` | Invalid, no PVs given | Removed |
| `vgcreate /dev/nvme0n2 /dev/nvme0n3` | Missing VG name | `vgcreate vg0 /dev/nvme0n2 /dev/nvme0n3` |
| `cp /etc/fstab /etc/hosts /etc/passwd` | No destination, so `cp` errors | Append `/lv0-data` |
| `sudo /etc/inittab ...` | Missing `cp`, and file does not exist | `sudo cp /etc/fstab /etc/hosts /etc/passwd /lv1-data` |
| `df -khT /grep vg` | `/grep` treated as a path | `df -khT \| grep vg` |
| `resize2fs /dev/vg0/lv0` before `lvreduce` | No target size, so FS stays 20G while LV becomes 10G (corruption) | `resize2fs /dev/vg0/lv0 10G` |
| `lvextend -L +10G` on lv1 after reduce | May fail, free space slightly under 10G | `lvextend -l +100%FREE` |
