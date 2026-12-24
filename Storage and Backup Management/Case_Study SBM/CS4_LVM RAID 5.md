# LVM RAID 5 Lab: Demo-vg / exam

## 1. Objective

Create a RAID 5 logical volume using LVM's native RAID support (`--type raid5`) across three NVMe disks, format it with ext4, mount it at `/exam-data`, persist the mount in `/etc/fstab`, and verify the layout.

## 2. Environment and Assumptions

| Item | Value |
|---|---|
| Disks | `/dev/nvme0n2`, `/dev/nvme0n3`, `/dev/nvme0n4` |
| Volume group | `Demo-vg` |
| Logical volume | `exam` (type `raid5`) |
| Filesystem | ext4 |
| Mount point | `/exam-data` |
| Privileges | `sudo` required for every command |

- The three disks were wiped in the previous step (no old signatures, no old PVs).
- A fresh VG is used. **If you kept `Demo-vg` from before, skip Step 1.**

## 3. Concepts

- **RAID 5** stripes data across disks and distributes one disk's worth of parity across all of them. It survives the loss of any one disk.
- **Minimum PVs:** RAID 5 needs at least **3** physical volumes.
- **`-i 2`** sets the number of data stripes. With 3 disks: 2 data stripes + 1 parity = 3 devices.
- **`-L 10G` is the usable size** of the LV. Parity overhead is added on top, so raw consumption is about 15G (5G per disk, plus small metadata).
- If you meant **10G of total raw space**, use `-L 5G` instead.
- Each leg is made of two hidden sub-LVs: `exam_rimage_N` (data/parity) and `exam_rmeta_N` (RAID metadata).

```
Usable = (N - 1) x per-disk-size = 2 x 5G = 10G
Raw    = N x per-disk-size       = 3 x 5G = 15G (+ metadata)
```

## 4. Procedure

### Step 1: Create PVs and VG

```bash
sudo pvcreate /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
sudo vgcreate Demo-vg /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
```

Check:

```bash
sudo pvs
sudo vgs Demo-vg
```

### Step 2: Create the RAID 5 LV

```bash
sudo lvcreate --type raid5 -i 2 -L 10G -n exam Demo-vg
sudo lvs -a -o +devices Demo-vg
```

| Option | Meaning |
|---|---|
| `--type raid5` | Use the LVM RAID 5 segment type |
| `-i 2` | 2 data stripes (plus 1 parity) |
| `-L 10G` | Usable LV size |
| `-n exam` | LV name |

The initial sync runs in the background. Monitor `Cpy%Sync`:

```bash
sudo lvs -a -o name,copy_percent,sync_action Demo-vg
```

You can wait for `Cpy%Sync` to reach `100.00`, or continue immediately, since the LV is usable during sync.

### Step 3: Format and mount

```bash
sudo mkfs.ext4 /dev/Demo-vg/exam
sudo mkdir -p /exam-data
sudo mount /dev/Demo-vg/exam /exam-data
echo "exam test" | sudo tee /exam-data/file1.txt
```

### Step 4: Persist in fstab (optional, recommended)

```bash
echo '/dev/mapper/Demo--vg-exam  /exam-data  ext4  defaults  0 0' | sudo tee -a /etc/fstab
sudo umount /exam-data
sudo mount -a
```

- Device-mapper doubles hyphens in the VG name: `Demo-vg` becomes `Demo--vg`, then `-exam` is appended.
- `umount` followed by `mount -a` proves the fstab entry works before a reboot does.
- A bad fstab line can break boot. Validate with:

```bash
sudo findmnt --verify
```

### Step 5: Verify

```bash
sudo lvs -a -o +devices,segtype Demo-vg
df -khT /exam-data
ls /exam-data
```

## 5. Expected Results

- `lvs` shows `exam` with segment type `raid5`, size `10.00g`, spread across three `exam_rimage_N` devices (and three `exam_rmeta_N`).
- `df` shows about `9.8G` on `/exam-data`, type `ext4` (ext4 reserves some space for metadata).
- `ls /exam-data` lists `file1.txt` and `lost+found`.

Illustrative `lvs` output (exact numbers vary):

```
LV                  VG       Attr       LSize   Cpy%Sync Devices
exam                Demo-vg  rwi-aor--- 10.00g  100.00   exam_rimage_0(0),exam_rimage_1(0),exam_rimage_2(0)
[exam_rimage_0]     Demo-vg  iwi-aor---  5.00g           /dev/nvme0n2(1)
[exam_rimage_1]     Demo-vg  iwi-aor---  5.00g           /dev/nvme0n3(1)
[exam_rimage_2]     Demo-vg  iwi-aor---  5.00g           /dev/nvme0n4(1)
[exam_rmeta_0]      Demo-vg  ewi-aor---  4.00m           /dev/nvme0n2(0)
[exam_rmeta_1]      Demo-vg  ewi-aor---  4.00m           /dev/nvme0n3(0)
[exam_rmeta_2]      Demo-vg  ewi-aor---  4.00m           /dev/nvme0n4(0)
```

Illustrative `df` output:

```
Filesystem                  Type  Size  Used Avail Use% Mounted on
/dev/mapper/Demo--vg-exam   ext4  9.8G   24K  9.3G   1% /exam-data
```

## 6. Optional: Check Redundancy and Health

```bash
sudo lvs -a -o name,lv_health_status,raid_sync_action,raid_mismatch_count Demo-vg
sudo lvchange --syncaction check Demo-vg/exam
```

`lv_health_status` should be empty (healthy). `partial` or `refresh needed` indicates a failed or stale leg.

## 7. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Insufficient suitable allocatable extents` | Disks too small for 10G usable (needs about 15G raw) | Use a smaller `-L` (for example `-L 5G`) |
| `Physical volume ... already in volume group` | Leftover metadata from the previous lab | `sudo wipefs -a /dev/nvme0nX` (destructive), then redo Step 1 |
| `device-mapper: ... already exists` | Old LV or mapping with same name | `sudo lvremove Demo-vg/exam` |
| `mount: special device ... does not exist` | LV not active | `sudo lvchange -ay Demo-vg/exam` |
| `mount -a` error after fstab edit | Typo in the line | Fix `/etc/fstab` before rebooting |

## 8. Cleanup (to reuse the disks)

```bash
sudo umount /exam-data
sudo sed -i '\|/exam-data|d' /etc/fstab
sudo lvremove -y Demo-vg/exam
sudo vgremove -y Demo-vg
sudo pvremove -y /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
sudo wipefs -a /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
```

## 9. Command Summary

```bash
sudo pvcreate /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
sudo vgcreate Demo-vg /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
sudo lvcreate --type raid5 -i 2 -L 10G -n exam Demo-vg
sudo mkfs.ext4 /dev/Demo-vg/exam
sudo mkdir -p /exam-data
sudo mount /dev/Demo-vg/exam /exam-data
echo "exam test" | sudo tee /exam-data/file1.txt
echo '/dev/mapper/Demo--vg-exam  /exam-data  ext4  defaults  0 0' | sudo tee -a /etc/fstab
sudo umount /exam-data && sudo mount -a
sudo lvs -a -o +devices,segtype Demo-vg
df -khT /exam-data
```
