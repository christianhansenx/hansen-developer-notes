# chx-dash-pc: Specification Review & Feature Suggestions

## 1. Review of Current Draft (`specification_001`)

Overall, this is a very solid hardware foundation. The Glovary J6412 fanless mini PC paired with 32GB RAM and a 1TB NVMe drive provides substantial headroom—more than enough for a lightweight kiosk browser while easily accommodating multiple Docker containers (such as local Volumio instances) down the road.

However, reviewing the OS and security requirements reveals a few architectural conflicts and technical nuances that need to be addressed before installation:

### A. Critical Conflict: Encrypted HD vs. Passwordless Kiosk Boot
* **The Issue:** Full-disk encryption (LUKS on Ubuntu) requires a passphrase to be entered at the console *before* the operating system boots. If the power flickers or the PC reboots, it will sit at a black boot prompt waiting for a keyboard password, breaking the "no password, anybody can use it" 24/7 kitchen appliance requirement.
* **Recommendations:**
  1. **Use Home-Directory / Partition Encryption Instead:** Leave the root OS partition unencrypted so the public `kiosk` user auto-boots straight to the dashboard. Encrypt only the `superuser` home directory (using `fscrypt` or `eCryptfs`) or a dedicated mounted volume for sensitive admin data.
  2. **Network-Bound Disk Encryption (NBDE):** If full-disk encryption is strictly required (e.g., against physical theft), implement `Clevis` + `Tang` so the PC automatically unlocks itself over the local Ethernet network at boot, only requiring a password if removed from your home LAN.

### B. Security Isolation & Superuser Session Management
* **Browser Sandboxing:** Even with a "disposable" public Google account, running a standard desktop session as the kiosk user can allow someone to open a terminal or file manager. Run the kiosk browser inside a restricted window manager (like `Openbox` or `Cage` for Wayland) or use **Ubuntu Frame** so users cannot escape the browser.
* **Superuser Auto-Lock Timer:** Your requirement for an easy logout and resettable countdown timer for root/admin sessions is great practice for a shared screen. 
  * *Implementation note:* Instead of logging into a full graphical desktop as `root` (which is discouraged on Ubuntu), log in as a standard admin user with `sudo` privileges. Use `xautolock` or a custom systemd/GNOME idle script tied to `loginctl lock-session` or `pkill -KILL -u adminuser` to automatically terminate the session after $X$ minutes of inactivity, accompanied by a simple desktop shortcut/widget to reset the timer or log out immediately.

### C. Hardware & Peripheral Notes
* **G20S Pro Air Remote:** In Linux, this USB dongle registers as a standard HID keyboard/mouse. The number keys (`0-9`) will emit standard keycodes (`KEY_0` through `KEY_9`). To make them trigger dashboard actions or switch views, your web dashboard (or a background daemon like `triggerhappy` / `evremap`) will need to map those number keys to specific URLs, macros, or API calls.
* **Touch Screen Calibration & Power:** Ensure BIOS is set to **"Restore on AC Power Loss = Power On"** so the PC recovers automatically after a power outage. Also, verify whether the touch screen gets its power from the PC's USB-C port or an external supply, as some mini PCs cut USB power during reboot cycles.

---

## 2. Suggested Features & Enhancements

Here are practical features tailored for a shared kitchen dashboard and media hub:

### Kitchen & Household Utility
* **Smart Screen Wake / Sleep (Anti-Burn-in & Energy Saving):**
  * Configure screen blanking after 10–15 minutes of inactivity so the kitchen isn't glowing at night.
  * Wake the screen automatically via touch, G20S remote movement, or by hooking into a local motion sensor / Home Assistant webhook when someone enters the kitchen.
* **Multi-Timer & Kitchen Utility Bar:**
  * A persistent top or bottom bar in the dashboard for quick-tap cooking timers (e.g., 3m, 5m, 10m, custom) with an audible chime through the USB loudspeakers—even when viewing other web pages or Google Drive recipes.
* **Shared Household Dashboard Widgets:**
  * Integrate a unified start page (such as **Homer**, **Homepage**, or **Dashy** running locally in Docker) that combines:
    * Quick-launch tiles for `volumio-kitchen.local` and `volumio-bedroom.local`.
    * Shared family Google Calendar & shopping/to-do list.
    * Local weather forecast and public transit departure times.
    * Direct links to a dedicated "Recipes" folder on the shared Google Drive.

### Audio & Media Enhancements
* **Unified Multi-Room Audio Control:**
  * Instead of switching between two separate browser tabs for the kitchen and bedroom Volumio devices, consider a lightweight unified controller (or Volumio's multi-room view / Snapcast integration) on the main screen to adjust volumes for both rooms simultaneously.
* **Physical Volume & Mute Override:**
  * Map the G20S Pro remote's hardware volume/mute buttons directly to ALSA/PipeWire (for local USB speakers) or via `curl` commands to the Volumio REST API (`http://volumio-kitchen.local/api/v1/commands/?cmd=volume...`) so volume works even if the browser isn't focused.
* **Bluetooth Audio Receiver Mode:**
  * Configure the Linux PC as an A2DP Bluetooth sink so family members or guests can quickly stream audio from their phones to the kitchen USB speakers without needing to use the dashboard.

### System Maintenance & Reliability
* **Auto-Refresh & Watchdog Script:**
  * A lightweight background script that checks network connectivity and reloads the kiosk browser if a local page crashes, freezes, or loses connection to Volumio.
* **Remote Management Stack:**
  * **SSH with Key-Only Auth:** For secure terminal administration.
  * **Tailscale or WireGuard:** Allows you to securely access the PC remotely from outside your home without exposing ports on your router.
  * **Cockpit or Portainer:** A web-based admin interface (accessible only to you) to easily manage system updates, monitor CPU/NVMe health, and spin up your future Dockerized Volumio containers.