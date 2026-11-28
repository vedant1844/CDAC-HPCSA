# Cockpit Web Console: `cockpit.socket` on Ubuntu/Debian

## 1. Overview

**Cockpit** is a web-based admin dashboard for Linux servers. It is accessed through a browser on **port 9090** and lets you manage the system without using the terminal.

**What you can do with it:**
- Monitor CPU, RAM, disk, and network usage live
- Start, stop, and enable systemd services
- Manage users, storage, and the firewall
- View logs and install updates
- Use a built-in browser terminal

**What `cockpit.socket` is:** a systemd *socket unit* that listens on port 9090. Cockpit does not run all the time. When someone connects, systemd starts `cockpit.service` on demand and stops it after it goes idle. This uses almost no resources while idle.

| Unit | Purpose |
|------|---------|
| `cockpit.socket` | Listens on TCP 9090 and starts Cockpit on demand |
| `cockpit.service` | The actual web service, started by the socket |

---

## 2. Supported Systems

| Distro | Notes |
|--------|-------|
| Ubuntu 20.04 / 22.04 / 24.04 | Available in the default repositories |
| Debian 11 / 12 | Available in the default repositories; newer builds in `backports` |

---

## 3. Install

```bash
sudo apt update
sudo apt install -y cockpit
```

On Ubuntu/Debian, installing the package normally enables and starts the socket automatically. To be sure, run:

```bash
sudo systemctl enable --now cockpit.socket
```

### Debian: newer version from backports (optional)

```bash
. /etc/os-release
echo "deb http://deb.debian.org/debian ${VERSION_CODENAME}-backports main" | sudo tee /etc/apt/sources.list.d/backports.list
sudo apt update
sudo apt install -y -t ${VERSION_CODENAME}-backports cockpit
```

### Ubuntu: newer version from backports (optional)

```bash
. /etc/os-release
sudo apt install -y -t ${VERSION_CODENAME}-backports cockpit
```

---

## 4. Verify

```bash
systemctl status cockpit.socket
systemctl is-enabled cockpit.socket
sudo ss -tlnp | grep 9090
```

Expected output:
- `Active: active (listening)`
- `enabled`
- a line showing `*:9090` listening

---

## 5. Open the Firewall

### UFW (Ubuntu default)

```bash
sudo ufw allow 9090/tcp
sudo ufw reload
sudo ufw status
```

### firewalld

```bash
sudo firewall-cmd --permanent --add-service=cockpit
sudo firewall-cmd --reload
```

### nftables / iptables

```bash
sudo iptables -A INPUT -p tcp --dport 9090 -j ACCEPT
```

---

## 6. Access the Web Console

Open in a browser:

```
https://<server-ip>:9090
```

Example:

```
https://172.16.0.128:9090
```

- Log in with an existing **Linux username and password**.
- The browser will show a **self-signed certificate warning**. Proceed past it (see section 9 to install a proper certificate).
- To run admin tasks, click **Administrative access** after logging in. This requires a user in the `sudo` group.

---

## 7. Optional Modules

Install only what you need:

```bash
sudo apt install -y cockpit-storaged        # disks, LVM, RAID, NFS
sudo apt install -y cockpit-networkmanager  # network config (needs NetworkManager)
sudo apt install -y cockpit-packagekit      # software updates
sudo apt install -y cockpit-sosreport       # diagnostic reports
sudo apt install -y cockpit-podman          # containers (Podman)
sudo apt install -y cockpit-machines        # virtual machines (KVM/libvirt)
```

> **Note:** Ubuntu Server uses **netplan** by default. The Networking page in Cockpit works best when NetworkManager manages the interfaces.

---

## 8. Common Configuration

### Change the port

```bash
sudo systemctl edit cockpit.socket
```

Add:

```ini
[Socket]
ListenStream=
ListenStream=9091
```

Apply:

```bash
sudo systemctl daemon-reload
sudo systemctl restart cockpit.socket
```

Remember to open the new port in the firewall.

### Allow root login (not recommended)

Root is blocked by default. Remove `root` from the block list:

```bash
sudo nano /etc/cockpit/disallowed-users
```

Prefer a normal user in the `sudo` group instead.

### Listen on a specific IP only

```bash
sudo systemctl edit cockpit.socket
```

```ini
[Socket]
ListenStream=
ListenStream=172.16.0.128:9090
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart cockpit.socket
```

### Set the idle timeout and other options

Create `/etc/cockpit/cockpit.conf`:

```ini
[Session]
IdleTimeout=15

[WebService]
AllowUnencrypted=false
```

`IdleTimeout` is in minutes. Restart afterwards:

```bash
sudo systemctl restart cockpit.socket
```

---

## 9. Use Your Own TLS Certificate

Cockpit uses a self-signed certificate by default. To use your own, place a certificate and key in `/etc/cockpit/ws-certs.d/`:

```bash
sudo cp mycert.crt /etc/cockpit/ws-certs.d/50-mycert.cert
sudo cp mycert.key /etc/cockpit/ws-certs.d/50-mycert.key
sudo systemctl restart cockpit.socket
```

Cockpit uses the file that sorts last alphabetically (highest number prefix).

---

## 10. Manage the Socket

```bash
sudo systemctl start cockpit.socket       # start now
sudo systemctl stop cockpit.socket        # stop now
sudo systemctl restart cockpit.socket     # restart
sudo systemctl enable cockpit.socket      # start at boot
sudo systemctl disable cockpit.socket     # do not start at boot
sudo systemctl enable --now cockpit.socket   # enable and start together
sudo systemctl disable --now cockpit.socket  # disable and stop together
```

---

## 11. Troubleshooting

| Problem | Fix |
|---------|-----|
| Page does not load | Check `systemctl status cockpit.socket` and that the firewall allows 9090 |
| `Connection refused` | Socket not running: `sudo systemctl enable --now cockpit.socket` |
| Port already in use | Find it: `sudo ss -tlnp \| grep 9090`, or change the port (section 8) |
| Login fails for root | Root is in `/etc/cockpit/disallowed-users`; use a sudo user |
| No Administrative access button | Add user to sudo: `sudo usermod -aG sudo <user>` |
| Networking/Storage page missing | Install the matching module (section 7) |
| Certificate warning | Expected with self-signed certs; install your own (section 9) |

View logs:

```bash
sudo journalctl -u cockpit.socket -u cockpit.service -e
```

---

## 12. Security Notes

- Expose port 9090 only to trusted networks. Prefer a VPN, SSH tunnel, or firewall allow-list.
- Do not allow root login.
- Keep the system updated: `sudo apt update && sudo apt upgrade`.
- Disable the socket if you do not use Cockpit:

```bash
sudo systemctl disable --now cockpit.socket
```

### Access via SSH tunnel (no firewall change needed)

```bash
ssh -L 9090:localhost:9090 user@172.16.0.128
```

Then open `https://localhost:9090` on your own machine.

---

## 13. Uninstall

```bash
sudo systemctl disable --now cockpit.socket
sudo apt remove --purge -y cockpit cockpit-*
sudo apt autoremove -y
```

---

## 14. Quick Reference

```bash
sudo apt update && sudo apt install -y cockpit
sudo systemctl enable --now cockpit.socket
sudo ufw allow 9090/tcp
# Browser: https://<server-ip>:9090
```
