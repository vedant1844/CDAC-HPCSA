# Troubleshooting Guide: VMware VM Fails to Power On from an NTFS Volume on Ubuntu

| Field | Value |
|---|---|
| **Document type** | Troubleshooting / Root Cause Analysis |
| **Date** | 2026-12-05 |
| **Host** | `pgcp-hpcsa@vedant` (Ubuntu, kernel `6.8.0-149-generic`) |
| **Hypervisor** | VMware Workstation |
| **Affected VM** | TrueNAS (`/VMWare/TrueNAS/TrueNAS.vmx`) |
| **Device** | `/dev/sda1` (NTFS, label `New Volume`, UUID `A49A9C8E9A9C5E9C`) |
| **Status** | Resolved |

---

## 1. Summary

An NTFS data volume holding VMware virtual machines had to be moved from `/mnt/vmdisk` to `/mnt/newvolume` and shown in the file-manager sidebar. After remounting with the in-kernel `ntfs3` driver, VMware could open the VM but failed to power it on with:

```
Unable to change virtual machine power state: Could not get snapshot information: Insufficient permissions.
Module 'Snapshot' power on failed.
Failed to start the virtual machine.
```

**Root cause:** the `ntfs3` driver returned `Input/output error` (EIO, errno 5) when VMware tried to create its lock directories (`*.lck`). VMware reported this as "Insufficient permissions", which is misleading: file permissions were correct.

**Resolution:** mount the volume with the FUSE-based `ntfs-3g` driver instead of `ntfs3`, and delete the stale `*.lck` directories.

---

## 2. Symptom Timeline

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `umount: /mnt/vmdisk: target is busy` | A running VM (`vmware-vmx`, PID 5105) held files open on the volume | Shut down the VM cleanly, then `umount` |
| 2 | `mount: wrong fs type, bad option, bad superblock` (ntfs3) | NTFS dirty flag set; `dmesg`: `volume is dirty and "force" flag is not set!` | `sudo ntfsfix -d /dev/sda1` |
| 3 | Volume not listed in the file dialog | Manual mounts under `/mnt` are hidden from the desktop (udisks/gvfs) | Add `x-gvfs-show` to the `/etc/fstab` entry |
| 4 | `Unable to open ... TrueNAS.vmx: Internal error` | Stale lock directories and a first-time open on the new path | Remove `*.lck`; reopen the VM |
| 5 | `Could not get snapshot information: Insufficient permissions` | `ntfs3` cannot create VMware lock entries (EIO) | Remount with `ntfs-3g` |

---

## 3. Diagnosis

### 3.1 Find what is holding the mount

```bash
cd ~
sudo fuser -vm /mnt/vmdisk
sudo lsof +f -- /mnt/vmdisk 2>/dev/null | head -20
```

Observed: `vmware-vmx` (PID 5105) with the CentOS 8 VM disks and snapshot delta disks (`*-000001.vmdk`) open.

### 3.2 Find why `ntfs3` refuses to mount

```bash
sudo dmesg | grep -iE 'ntfs|sda1' | tail -10
```

Observed:

```
ntfs3: sda1: It is recommened to use chkdsk.
ntfs3: sda1: volume is dirty and "force" flag is not set!
```

### 3.3 Find why the VM will not power on

```bash
grep -iE 'snapshot|permission|denied|lock|error' /mnt/newvolume/VMWare/TrueNAS/vmware.log | tail -20
```

Key log lines:

```
FILE: FileLockCreateEntryDirectory creation failure on '.../TrueNAS.vmsd.lck': Input/output error
SnapshotMapErrno: Unexpected error code: 5
SNAPSHOT: SnapshotConfigInfoLockVmsd: Failed to lock '.../TrueNAS.vmsd': 'Insufficient permissions'.
SNAPSHOT: SnapshotConfigInfoReadEx failed for file 'TrueNAS.vmx': Insufficient permissions (10)
```

**Interpretation:** the file and directory permissions (`ls -la`) were normal (`pgcp-hpcsa:pgcp-hpcsa`). The failure was at lock-directory creation (`Input/output error`), which VMware's snapshot module maps to "Insufficient permissions".

---

## 4. Resolution

### 4.1 Shut down VMs and release the old mount

```bash
vmrun list
vmrun stop "/mnt/vmdisk/VMWare/CentOS/CentOS 8 64-bit/CentOS 8 64-bit.vmx" soft
sudo fuser -vm /mnt/vmdisk          # only "kernel mount" should remain
sudo umount /mnt/vmdisk
```

Do not use `fuser -km` on a mount holding VMware disks; killing `vmware-vmx` abruptly can corrupt snapshot delta disks.

### 4.2 Clear the NTFS dirty flag

```bash
sudo ntfsfix -d /dev/sda1
```

`ntfsfix -n` is a dry run only and does not clear the flag.

### 4.3 Mount with ntfs-3g and remove stale locks

```bash
pkill -f vmware-vmx; pkill -x vmware
cd ~
sudo umount /mnt/newvolume
sudo ntfsfix -d /dev/sda1
sudo mount -t ntfs-3g -o uid=1000,gid=1000,big_writes /dev/sda1 /mnt/newvolume
findmnt /mnt/newvolume
rm -rf /mnt/newvolume/VMWare/TrueNAS/*.lck
vmware "/mnt/newvolume/VMWare/TrueNAS/TrueNAS.vmx" &
```

If `mount.ntfs-3g` is missing:

```bash
sudo apt install -y ntfs-3g
```

When VMware asks whether the VM was moved or copied, choose **I moved it**.

### 4.4 Make the mount persistent and visible in the file dialog

```bash
sudo sed -i '\#/mnt/vmdisk#d; \#/mnt/newvolume#d' /etc/fstab
echo 'UUID=A49A9C8E9A9C5E9C /mnt/newvolume ntfs-3g defaults,uid=1000,gid=1000,big_writes,nofail,x-gvfs-show,x-gvfs-name=New\040Volume 0 0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
findmnt --verify | grep newvolume || echo "fstab OK"
```

| Option | Purpose |
|---|---|
| `nofail` | Boot continues if the volume fails to mount |
| `x-gvfs-show` | Lists the volume in the file manager and file dialogs |
| `x-gvfs-name=New\040Volume` | Display name (`\040` = space) |
| `big_writes` | Larger write blocks; better throughput on ntfs-3g |

---

## 5. Verification

```bash
findmnt /mnt/newvolume                                   # FSTYPE should be fuseblk
ls -ld /mnt/newvolume /mnt/newvolume/VMWare/TrueNAS      # owner should be your user
grep -iE 'FileLockCreateEntryDirectory|Input/output' /mnt/newvolume/VMWare/TrueNAS/vmware.log | tail -5
```

Expected results:

- `FSTYPE` is `fuseblk` (ntfs-3g), not `ntfs3`.
- No `FileLockCreateEntryDirectory ... Input/output error` lines in a new `vmware.log`.
- The VM powers on without the snapshot error.

Note: `findmnt` on ntfs-3g shows `user_id=0,group_id=0`. That is the FUSE daemon's own identity, not the file owner. If files appear owned by `root`, remount with `-o uid=1000,gid=1000,umask=022`.

---

## 6. Fallback Options

### 6.1 Disable VMware file locking (last resort)

Only if ntfs-3g still fails. Power off the VM first:

```bash
cd /mnt/newvolume/VMWare/TrueNAS
cp TrueNAS.vmx TrueNAS.vmx.bak
printf '%s\n' 'disk.locking = "FALSE"' 'mainMem.useNamedFile = "FALSE"' >> TrueNAS.vmx
```

This removes VMware's protection against two VMs opening the same disk. Do not run the same VM twice while it is set.

### 6.2 Run the VM from ext4 (recommended long term)

```bash
mkdir -p ~/vms && cp -r /mnt/newvolume/VMWare/TrueNAS ~/vms/
rm -rf ~/vms/TrueNAS/*.lck
vmware ~/vms/TrueNAS/TrueNAS.vmx &
```

---

## 7. Root Cause Analysis

| Question | Answer |
|---|---|
| What failed? | VMware could not create `*.lck` lock directories on the volume |
| Why? | `ntfs3` returned EIO (errno 5) for VMware's lock-directory pattern |
| Why was the message misleading? | VMware's snapshot module maps unknown errno 5 to "Insufficient permissions (10)" |
| Why was the volume hard to remount? | NTFS dirty flag, set while a VM held the volume open |
| Why was it missing from the file dialog? | Manual `/mnt` mounts are hidden from gvfs without `x-gvfs-show` |

---

## 8. Prevention and Best Practices

1. **Use `ntfs-3g` for VMware on NTFS.** Avoid `ntfs3` for hosting VM files.
2. **Prefer ext4 for VM storage** on Linux hosts. NTFS under Linux is slower and less reliable for VM workloads.
3. **Shut down VMs before unmounting.** Use guest shutdown or `vmrun stop <vmx> soft`; never `kill -9`.
4. **Check Windows Fast Startup** if the volume is shared with a dual-boot Windows install. A hibernated volume stays dirty. Disable with `powercfg /h off` in Windows.
5. **Always pass `nofail`** on removable or secondary-volume fstab entries.
6. **Back up `.vmx` files** before editing them.
7. **Read `vmware.log` first.** The GUI error text can differ from the real error.

---

## 9. Quick Reference

| Task | Command |
|---|---|
| List processes using a mount | `sudo fuser -vm <mountpoint>` |
| List open files on a mount | `sudo lsof +f -- <mountpoint>` |
| Check running VMs | `vmrun list` |
| Graceful VM stop | `vmrun stop "<path>.vmx" soft` |
| Clear NTFS dirty flag | `sudo ntfsfix -d <device>` |
| Mount with ntfs-3g | `sudo mount -t ntfs-3g -o uid=1000,gid=1000 <device> <mountpoint>` |
| Show mount details | `findmnt <mountpoint>` |
| Search VMware errors | `grep -iE 'lock\|snapshot\|error' vmware.log \| tail -20` |
| Remove stale locks (VM off) | `rm -rf <vm-folder>/*.lck` |
| Validate fstab | `findmnt --verify` |
