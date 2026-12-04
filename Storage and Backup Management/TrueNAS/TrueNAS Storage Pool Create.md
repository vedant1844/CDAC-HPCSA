# TrueNAS SCALE: Creating a Storage Pool

**Pool Name:** `HPCSA_Pool`
**Disks Used:** 4 × 20 GB

---

## Step 1: Open Pool Creation

1. Log in to the TrueNAS web UI.
2. On the **Dashboard**, go to **Storage**.
3. Click **Create Pool**.

---

## Step 2: Name the Pool

1. In the **Name** field, enter:

   ```
   HPCSA_Pool
   ```

2. Enable **Allow Non-serialized Disks** (required because VM disks do not report serial numbers).
3. Click **Next**.

---

## Step 3: Configure the Data Layout

1. Select **Manual Layout**.
2. Click **Add** (to add a VDEV).
3. **Drag and drop all 4 disks** (the 20 GB disks) into the VDEV.
4. Click **Next** through the remaining sections.

---

## Step 4: Review and Create

1. On the **Review** page, verify:
   - Pool name: `HPCSA_Pool`
   - Data VDEV contains the 4 × 20 GB disks
2. Click **Create Pool**.
3. Confirm the warning (existing data on the disks will be erased).
4. Click **Done**.

---

## Result

The storage pool `HPCSA_Pool` is created and appears under **Storage** on the Dashboard, ready for creating datasets and shares.
