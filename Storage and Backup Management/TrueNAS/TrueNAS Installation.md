# TrueNAS SCALE Installation on VMware

**ISO:** `TrueNAS-SCALE-25.10.8.iso`

---

## Step 1: Create the Virtual Machine

1. In VMware, click **Create a New Virtual Machine**.
2. Choose **I will install the operating system later**.
3. Guest OS: **Linux** → Version: **Other Linux 6.x kernel 64-bit**.
4. Configure the VM as follows:

| Setting | Value |
|---|---|
| VM Name | TrueNAS |
| Processors | 2 |
| Cores per processor | 2 |
| Total cores | 4 |
| RAM | 8 GB |
| Network | NAT |
| Disk size | 40 GB |
| Disk type | Store as a single disk |

---

## Step 2: Add Storage Disks

1. Go to **Edit virtual machine settings**.
2. Click **Add** → **Hard Disk**.
3. Add **4 disks of 20 GB each** (recommended for a storage pool).
4. For each disk, select **Store virtual disk as a single file**.

Final disk layout:

| Disk | Size | Purpose |
|---|---|---|
| Disk 1 | 40 GB | OS (boot) |
| Disk 2 | 20 GB | Data |
| Disk 3 | 20 GB | Data |
| Disk 4 | 20 GB | Data |
| Disk 5 | 20 GB | Data |

---

## Step 3: Attach the ISO

1. In **Edit virtual machine settings**, select **CD/DVD**.
2. Choose **Use ISO image file**.
3. Browse and select `TrueNAS-SCALE-25.10.8.iso`.
4. Click **OK**.

---

## Step 4: Install TrueNAS

1. **Power on** the virtual machine.
2. At the installer menu, choose **Install/Upgrade**.
3. Select the **40 GB disk** using the **Space Bar** (`*` appears next to it).
4. Select **Yes** to confirm the disk will be erased.
5. Choose the **Administrative User** and set a **password**.
6. Select **OK**, then **Yes** to proceed.
7. After the installation completes, choose **Reboot System**.

---

## Step 5: Access the Web UI

1. After reboot, the console displays the web interface **IP address**.
2. Open a web browser and enter that IP address, for example:

   ```
   http://<IP-address-shown-on-console>
   ```

3. Log in with:
   - **Username:** `truenas_admin`
   - **Password:** the password set during installation
4. The **TrueNAS web UI** (dashboard) opens.

---

## Result

TrueNAS SCALE is installed and accessible through the web UI. The 4 × 20 GB disks are ready to be used for creating a storage pool.
