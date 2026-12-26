# chx-dash-pc: Step-by-Step Foundation Installation Guide

This document provides the complete, step-by-step procedure for the foundational setup of your **Glovary Fanless Industrial Mini PC (Intel J6412)** with **32GB DDR4 RAM** and **1TB NVMe SSD**.

It covers:
1. **BIOS / UEFI Configuration** (24/7 cabinet readiness & security)
2. **Ubuntu Server 24.04 LTS Installation** (Minimal base OS + LUKS Full-Disk Encryption)
3. **Network-Bound Disk Encryption (NBDE)** (Unattended network-based unlocking via Clevis & Tang)

> **Why Ubuntu Server 24.04 LTS?**  
> Installing Ubuntu Server instead of Ubuntu Desktop avoids heavy desktop bloat, unnecessary background services, and snap/GUI overhead. It gives you a clean, minimal foundation on which we will later install only the bare-minimum graphical display server and kiosk browser—while keeping plenty of headroom for your future Dockerized Volumio instances.

---

## Prerequisites & Preparation

Before starting, ensure you have:
* **Hardware assembled:** Crucial 32GB DDR4 SODIMM and Tranzip 1.0TB NVMe SSD installed inside the Glovary J6412 mini PC.
* **Peripherals connected:**
  * Touch screen connected via HDMI (and USB-C for touch).
  * USB keyboard with mouse roller connected.
  * **Wired Ethernet cable** connected directly to your home router/switch (required for NBDE network unlocking at boot).
* **Bootable USB Drive:**
  1. Download **Ubuntu Server 24.04 LTS (64-bit)** ISO from `ubuntu.com/download/server`.
  2. Flash the ISO onto a USB flash drive (8GB+) using **BalenaEtcher**, **Rufus**, or **Raspberry Pi Imager** (Use Custom Image).
* **A Local Tang Server:**
  * To use NBDE, you need a lightweight **Tang** server running somewhere else on your always-on home network (e.g., on an existing Raspberry Pi, NAS, or home server). *Appendix A at the bottom of this guide shows how to spin one up in 2 minutes.*

---

## Phase 1: Configure BIOS / UEFI

Because the mini PC will live inside a kitchen cabinet without easy access to its physical power button, the BIOS must be configured for automatic power recovery and hardware security.

1. **Enter BIOS Setup:**
   * Plug in the power supply and turn on the mini PC.
   * Immediately and repeatedly press **Del** or **F2** on your USB keyboard until the UEFI/BIOS setup utility appears.
2. **Enable Auto Power-On (AC Power Loss Recovery):**
   * Navigate to the **Chipset**, **Advanced**, or **Power Management** menu (varies slightly by AMI BIOS revision on Glovary boards).
   * Find **State After G3** or **Restore on AC Power Loss**.
   * Change the setting from `Power Off` / `S5` to **`Power On` / `S0`**.
   * *Purpose:* If power to the kitchen cabinet trips or flickers, the PC will automatically boot back into the kitchen dashboard as soon as electricity returns.
3. **Verify TPM 2.0 & Security:**
   * Navigate to **Security** or **Advanced > Trusted Computing**.
   * Ensure **Security Device Support** and **Intel PTT (Platform Trust Technology)** are set to **`Enabled`**.
   * Ensure **Secure Boot** is set to **`Enabled`** (Standard mode).
4. **Set Boot Priority (Optional):**
   * Insert your Ubuntu Server USB drive.
   * Under the **Boot** tab, ensure your USB drive is listed as **Boot Option #1** (or use **F7 / F11** during startup to open the one-time Boot Menu).
5. **Save and Exit:**
   * Press **F4** (or navigate to **Save & Exit > Save Changes and Reset**) and confirm **Yes**.

---

## Phase 2: Install Ubuntu Server 24.04 LTS with LUKS Encryption

Once the PC reboots from the USB flash drive, follow the text-based Ubuntu installer (`Subiquity`):

1. **Language & Keyboard:**
   * Select **English** (recommended for easier troubleshooting and logs).
   * Select your physical keyboard layout (e.g., **Swedish** or **English (US)**) and select **Done**.
2. **Type of Install:**
   * Choose **Ubuntu Server** (standard). Do *not* select "minimized" unless you are comfortable manually installing standard CLI tools later.
3. **Network Connections:**
   * Your wired Ethernet interface (e.g., `enp1s0` or `eth0`) should automatically acquire an IP address via DHCP.
   * *Tip:* Reserve a static IP for this MAC address in your home router so you can always reach it reliably via SSH and remote admin tools.
   * Select **Done**.
4. **Proxy & Mirror:**
   * Leave **Proxy address** blank and select **Done**.
   * Accept the default Ubuntu archive mirror and select **Done**.
5. **Guided Storage Configuration (CRITICAL STEP):**
   * Select **Use an entire disk** and choose your **1TB Tranzip NVMe SSD**.
   * Check the box for **[X] Set up this disk as an LVM group**.
   * Check the box for **[X] Encrypt the LVM group with LUKS**.
   * **Choose a passphrase:** Enter a strong recovery passphrase.
     * *Important:* Write this passphrase down and store it safely. Even though NBDE will unlock the drive automatically on your home network, this passphrase acts as your physical master recovery key if your home network or Tang server is ever offline.
   * Select **Done**.
6. **Storage Configuration Summary:**
   * Review the partition layout:
     * `/boot/efi` (unencrypted EFI system partition)
     * `/boot` (unencrypted boot partition — *required* so the kernel and Clevis network stack can load before decrypting the root volume)
     * `ubuntu-vg / ubuntu-lv` (LUKS-encrypted LVM volume containing `/`)
   * Select **Done** and confirm **Continue** on the destructive action warning.
7. **Profile Setup (Admin / Superuser Account):**
   * **Your name:** e.g., `Admin`
   * **Your server's name (hostname):** `chx-dash-pc`
   * **Pick a username:** e.g., `chxadmin` *(Note: We will create the restricted passwordless `kiosk` user separately in the next phase).*
   * **Choose a password:** Enter a strong password for `sudo` / root administration.
   * Select **Done**.
8. **Upgrade to Ubuntu Pro:**
   * Select **Skip for now** and press **Done**.
9. **SSH Setup:**
   * Check **[X] Install OpenSSH server** so you can manage the PC remotely from another computer.
   * Leave "Import SSH identity" as **No** (you can add SSH keys later) and select **Done**.
10. **Featured Server Snaps:**
    * Leave all snaps unchecked (we will install Docker cleanly via official apt repositories later) and select **Done**.
11. **Complete Installation:**
    * Wait for the installation and security updates to finish.
    * When prompted, select **Reboot Now**.
    * **Remove the USB flash drive** when prompted on screen and press **Enter**.
12. **First Boot Verification:**
    * On this first boot, the PC will pause at a prompt asking:  
      `Please unlock disk dm_crypt-0:`
    * Type your LUKS recovery passphrase and press **Enter**.
    * Log in at the terminal prompt using your `chxadmin` username and password.

---

## Phase 3: Configure Network-Bound Disk Encryption (NBDE)

Now that Ubuntu is running, we will install **Clevis** so the mini PC automatically fetches its decryption key over your local network during boot—eliminating the need to ever type a password at startup while keeping the NVMe drive fully encrypted at rest.

### 1. Update System & Install Clevis Packages
Log into your `chx-dash-pc` terminal (locally or via `ssh chxadmin@chx-dash-pc.local`) and run:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install clevis clevis-luks clevis-initramfs initramfs-tools -y
```

### 2. Identify Your Encrypted Partition
Verify the exact device path of your LUKS-encrypted NVMe partition:

```bash
lsblk -f
```

Look for the partition with `FSTYPE` equal to **`crypto_LUKS`**. On a standard NVMe installation, this is typically `/dev/nvme0n1p3`. *(Adjust the command below if yours is different).*

### 3. Bind the LUKS Volume to Your Tang Server
Run the `clevis luks bind` command, replacing `<TANG-SERVER-IP>` with the static IP address of your local Tang server (e.g., `192.168.1.50`):

```bash
sudo clevis luks bind -d /dev/nvme0n1p3 tang '{"url":"http://<TANG-SERVER-IP>"}'
```

1. **Trust the Server Key:** Clevis will display the cryptographic thumbprint of your Tang server and ask:  
   `Do you wish to initialize tang? [ynYN]`  
   Type **`y`** and press **Enter**.
2. **Enter Existing LUKS Passphrase:** When prompted (`Enter existing LUKS password:`), enter the recovery passphrase you created during the Ubuntu installation in Phase 2.

*Verify the binding succeeded:*
```bash
sudo clevis luks list -d /dev/nvme0n1p3
```
You should see slot `1: tang '{"url":"http://<TANG-SERVER-IP>"}'` listed.

### 4. Configure Early-Boot Networking & Rebuild Initramfs
For Clevis to contact your Tang server *before* the hard drive is unlocked, the Linux initial RAM disk (`initramfs`) must bring up the Ethernet interface via DHCP during early boot.

1. Open the initramfs configuration file:
   ```bash
   sudo nano /etc/initramfs-tools/initramfs.conf
   ```
2. Ensure the `DEVICE=` line is set to use any active wired interface automatically (or leave empty/unset so `ip=dhcp` probes all NICs), and verify `BUSYBOX=auto`. Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).
3. Ensure the GRUB kernel command line passes `ip=dhcp` to the early boot environment:
   ```bash
   sudo nano /etc/default/grub
   ```
   Locate `GRUB_CMDLINE_LINUX_DEFAULT` and update it so it includes `ip=dhcp`:
   ```text
   GRUB_CMDLINE_LINUX_DEFAULT="ip=dhcp"
   ```
   Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).
4. Update GRUB and rebuild the `initramfs` image:
   ```bash
   sudo update-grub
   sudo update-initramfs -u -k all
   ```

### 5. Final Verification Test
Test the unattended encrypted boot sequence:

```bash
sudo reboot
```

**Expected Result:**
1. The BIOS POST screen appears and hands off to GRUB.
2. The kernel loads `initramfs`, acquires a local IP address over Ethernet, queries your Tang server, and **automatically unlocks the LUKS encrypted NVMe drive** without prompting for a passphrase.
3. Within ~10–15 seconds, the system arrives cleanly at the `chx-dash-pc login:` prompt.

*(Optional Security Test: Unplug the Ethernet cable and reboot. The system will pause at the LUKS passphrase prompt—proving that if the PC is ever stolen or removed from your home network, the drive remains locked and unreadable).*

---

## Appendix A: Setting Up a Local Tang Server (If Needed)

If you do not already have a Tang server running on your home network, you can install it on any always-on Linux machine or Raspberry Pi on your LAN (such as one of your existing Volumio Raspberry Pis, if Debian-based, or a home server/NAS):

```bash
# On your separate home server / Raspberry Pi:
sudo apt update
sudo apt install tang -y

# Enable and start the Tang socket (listens on port 80 by default)
sudo systemctl enable --now tangd.socket
```

If port `80` is already used by a web server on that host, change Tang's listening port (e.g., to port `8080`):
```bash
sudo systemctl edit tangd.socket
```
Add:
```ini
[Socket]
ListenStream=
ListenStream=8080
```
Then reload and restart:
```bash
sudo systemctl daemon-reload
sudo systemctl restart tangd.socket
```
*(If using a custom port, include it in the Clevis bind URL: `'{"url":"http://<TANG-SERVER-IP>:8080"}'`).*