# Software RAID vs Hardware RAID

## 1. Software RAID

The OS (kernel) manages RAID using the host CPU and plain disks or HBAs.

### Common implementations

| Tool | OS | Notes |
|---|---|---|
| **mdadm (md)** | Linux | Standard. RAID 0/1/4/5/6/10. |
| **LVM RAID** | Linux | RAID via `lvcreate --type raid1`, uses the md kernel code underneath. |
| **ZFS (RAIDZ1/2/3, mirrors)** | Linux, BSD, Solaris | Checksums, self-healing, snapshots. Combines RAID and filesystem. |
| **Btrfs RAID** | Linux | RAID 0/1/10 are stable. RAID 5/6 are still considered risky. |
| **Storage Spaces** | Windows | Mirror and parity. |

### Pros

- No extra hardware cost.
- Not tied to a controller. Move the disks to any Linux box and run `mdadm --assemble --scan`.
- Flexible: you can RAID partitions, mix disk sizes, and reshape arrays online.
- Good tooling and monitoring (`mdadm --monitor`, `/proc/mdstat`).

### Cons

- Uses CPU and RAM, which is noticeable for RAID 5/6 parity on busy systems.
- No battery-backed write cache. A power loss mid-write can cause the "write hole" on RAID 5/6 unless you use a write journal or bitmap.
- Booting from a degraded array needs the bootloader installed on every member disk.
- The OS must be running to manage the array.

### mdadm full lifecycle

```bash
# Create RAID 1 (two disks)
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# Format and mount
mkfs.ext4 /dev/md0
mkdir -p /raid-data
mount /dev/md0 /raid-data

# Persist the array config (RHEL/CentOS)
mdadm --detail --scan >> /etc/mdadm.conf
# Debian/Ubuntu: >> /etc/mdadm/mdadm.conf && update-initramfs -u

# Persist the mount
echo "UUID=$(blkid -s UUID -o value /dev/md0) /raid-data ext4 defaults,nofail 0 0" >> /etc/fstab

# Status
cat /proc/mdstat
mdadm --detail /dev/md0

# Simulate failure and replace a disk
mdadm /dev/md0 --fail /dev/sdb
mdadm /dev/md0 --remove /dev/sdb
mdadm /dev/md0 --add /dev/sdd
watch cat /proc/mdstat          # watch the rebuild

# Add a hot spare (RAID 1/5/6/10)
mdadm /dev/md0 --add-spare /dev/sde

# Grow RAID 5 from 3 to 4 disks
mdadm --add /dev/md0 /dev/sde
mdadm --grow /dev/md0 --raid-devices=4
resize2fs /dev/md0

# Email alerts
mdadm --monitor --scan --mail=you@example.com --daemonise

# Tear down
umount /raid-data
mdadm --stop /dev/md0
mdadm --zero-superblock /dev/sdb /dev/sdc
```

---

## 2. Hardware RAID

A dedicated controller (PCIe card or onboard chip, e.g. Broadcom/LSI MegaRAID, Dell PERC, HPE Smart Array) with its own processor and cache handles RAID. The OS sees a single logical disk.

### Key components

- **RAID-on-Chip (ROC):** dedicated processor for XOR and parity math.
- **Cache (DRAM):** speeds up writes (write-back mode).
- **BBU / supercapacitor + flash (CacheVault):** protects the cache during power loss. Without it, write-back should be disabled.
- **Firmware and BIOS utility:** configure arrays before the OS boots (Ctrl+R for LSI/PERC, F8 for HPE).

### Pros

- Offloads parity from the CPU.
- Write-back cache with BBU gives strong write performance, especially RAID 5/6.
- OS-independent: arrays are visible to the bootloader, and any OS can boot from them.
- Hot-swap support with automatic rebuilds and enterprise vendor tools.

### Cons

- Cost, plus a battery or supercap that needs replacing.
- **Controller lock-in:** if the card dies, you often need the same or a compatible model and firmware to read the disks.
- Opaque, with proprietary tools and vendor-specific behavior.
- Controller firmware bugs can corrupt arrays.
- Often hides SMART and raw disk details unless you use passthrough.

### Managing with storcli (Broadcom/LSI/PERC)

```bash
# Controller overview
storcli64 /c0 show

# Physical drives (note the enclosure:slot IDs)
storcli64 /c0/eall/sall show

# Create RAID 1 from enclosure 252, slots 0 and 1
storcli64 /c0 add vd type=raid1 drives=252:0-1

# Create RAID 5 with write-back cache and read-ahead
storcli64 /c0 add vd type=raid5 drives=252:0-3 wb ra

# Show virtual drives
storcli64 /c0/vall show

# Replace a failed disk and rebuild
storcli64 /c0/e252/s1 set offline
storcli64 /c0/e252/s1 start rebuild
storcli64 /c0/e252/s1 show rebuild

# Hot spare
storcli64 /c0/e252/s4 add hotsparedrive

# Battery/CacheVault status
storcli64 /c0/cv show all
```

Replace `252` with your enclosure ID from `show`. On Dell servers the tool is `perccli64` with the same syntax.

---

## 3. Third type: firmware / "fake" RAID

Onboard chipset RAID (Intel RST/VROC, AMD RAIDXpert) is configured in BIOS, but the CPU still does the work through a driver.

- It is effectively software RAID with a BIOS front end.
- Linux handles Intel RST natively through mdadm (`imsm` metadata).
- Usually the worst of both worlds, so most admins prefer plain mdadm.

---

## 4. Side-by-side comparison

| Aspect | Software RAID | Hardware RAID |
|---|---|---|
| **Cost** | Free | $200 to $1000+ |
| **CPU usage** | Uses host CPU | Offloaded to controller |
| **Write performance (RAID 5/6)** | Good, but parity costs CPU | Better with write-back cache and BBU |
| **Power-loss protection** | Needs UPS, bitmap, or journal | BBU/supercap protects cache |
| **Portability** | Any machine with the same OS | Needs a compatible controller |
| **Boot support** | Needs bootloader on all disks | Transparent to the BIOS |
| **Monitoring** | `mdadm`, `smartctl`, scripts | Vendor tools (`storcli`, iDRAC) |
| **SMART access** | Direct | Needs passthrough flags (`smartctl -d megaraid,N`) |
| **Flexibility** | High (reshape, mix partitions) | Limited by firmware |
| **Single point of failure** | None (just disks) | Controller and cache battery |
| **Typical use** | Cloud, labs, home, modern servers | Traditional enterprise servers, Windows and VMware hosts |

---

## 5. Which to choose

- **Linux server, labs, home NAS, cloud VMs:** software RAID (mdadm or ZFS). Modern CPUs handle parity easily.
- **Enterprise server with heavy random writes on RAID 5/6, or VMware/Windows hosts without native software RAID:** hardware RAID with BBU.
- **ZFS, Ceph, or similar:** use an **HBA in IT/JBOD mode**, not hardware RAID. These systems need direct disk access.
- **Never** put ZFS or Btrfs on top of a hardware RAID volume if you can avoid it. It defeats their self-healing.

> **RAID is not a backup.** It protects against disk failure, not deletion, corruption, ransomware, or fire. Keep separate backups.
