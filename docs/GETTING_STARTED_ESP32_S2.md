# ESP32-S2 — step-by-step setup guide

This guide is for **first-time ESP32 users** who have an **ESP32-S2** board and want to flash and run this project safely and legally.

---

## What you are building (plain English)

You are turning a small Wi-Fi microcontroller into a **portable security lab tool**. After flashing:

1. The board creates its own Wi-Fi network (or can mimic another network in a controlled test).
2. You open a **web dashboard in your browser** (no screen on the board required).
3. From that dashboard you can run **authorized** tests: scan nearby Wi-Fi, capture packets, practice captive-portal scenarios, and similar features described in the main [README](../README.md).

This is **not** a toy router. Treat it like professional test equipment: use it only on networks and devices you **own** or have **written permission** to test.

---

## What is an ESP32-S2?

| Term | Meaning |
|------|---------|
| **ESP32-S2** | A Wi-Fi chip made by Espressif, sold on cheap dev boards |
| **Dev board** | The purple/black PCB with USB port, often labeled `ESP32-S2` or `Saola-1` |
| **Firmware** | The program you flash onto the chip (this repository builds it) |
| **Flash** | Copy firmware from your PC to the board over USB |

Your board in PlatformIO is configured as **`esp32-s2-saola-1`** (see `platformio.ini` → environment `esp32s2`).

---

## What you need

### Hardware

- ESP32-S2 development board (USB connector — usually **USB-C** or **micro-USB** depending on the board)
- **Data-capable** USB cable (many cables are charge-only and will not flash)
- A computer running **Linux**, **macOS**, or **Windows**

### Software

- **Cursor** or **Visual Studio Code**
- **PlatformIO** extension ([install guide](https://platformio.org/install/ide?install=vscode))
- On **Linux**: your user may need permission to access the serial port (see [Troubleshooting](#troubleshooting))

### Optional (easiest first flash)

- [Online web flasher](https://espwifiphisher.alexxdal.com/) — flash prebuilt firmware in the browser (Chrome/Edge). Good if you want to try the tool before building from source.

---

## Step 1 — Install PlatformIO

1. Open **Cursor** or **VS Code**.
2. Extensions → search **PlatformIO IDE** → Install.
3. Restart the editor if prompted.
4. **File → Open Folder** → select this project folder (`ESP32-WiFi-Phisher`).

PlatformIO will download the ESP32 toolchain the first time you build (can take several minutes).

---

## Step 2 — Connect the ESP32-S2

1. Plug the board into USB.
2. Note which port appears:
   - **Linux**: `ls /dev/ttyACM*` or `ls /dev/ttyUSB*`
   - **PlatformIO**: bottom status bar or **PlatformIO → Devices**

If no port appears, try another cable or USB port.

---

## Step 3 — Select the ESP32-S2 build target

1. Open **PlatformIO Home** (alien head icon) or the PlatformIO sidebar.
2. Under **Project Environments**, click **`esp32s2`** (not `esp32s3` or `esp32`).
3. This tells PlatformIO to compile firmware for your S2 chip.

---

## Step 4 — Build the firmware

1. Click **Build** (checkmark) for environment `esp32s2`, or run in the project terminal:

   ```bash
   pio run -e esp32s2
   ```

2. Wait until you see **SUCCESS**. The first build downloads tools and libraries and can take a long time.

---

## Step 5 — Upload firmware to the board

1. Keep the board connected.
2. Click **Upload** (right arrow) for `esp32s2`, or:

   ```bash
   pio run -e esp32s2 -t upload
   ```

3. If upload fails with “port not found”, set the port explicitly:

   ```bash
   pio run -e esp32s2 -t upload --upload-port /dev/ttyACM0
   ```

   (Replace `/dev/ttyACM0` with your actual port.)

**ESP32-S2 note:** Some boards need **boot mode**: hold **BOOT**, tap **RESET**, release **BOOT**, then upload again.

---

## Step 6 — Upload the web UI files (important)

The admin pages live in flash storage separate from the main program. Upload them once after firmware (and again if you change files under `data/`):

1. PlatformIO: **Project Tasks → esp32s2 → Platform → Upload Filesystem Image**

   Or in terminal:

   ```bash
   pio run -e esp32s2 -t uploadfs
   ```

2. Wait for SUCCESS.

---

## Step 7 — Open the serial monitor (optional debugging)

```bash
pio device monitor -e esp32s2
```

Press `Ctrl+C` to exit. You should see boot logs if the firmware started correctly.

---

## Step 8 — Use the device (lab workflow)

1. On your phone or laptop, open Wi-Fi settings.
2. Connect to the default access point (unless you changed it in a prior session):
   - **SSID:** `MagicWifi`
   - **Password:** `MagicWifi1234`
3. Open a browser and go to:

   ```text
   http://192.168.4.1/admin.html
   ```

4. Explore the dashboard: status, scans, and scenarios are documented in the main README **Usage** section.

Change default SSID/password in the admin UI before any real deployment test.

---

## Step 9 — Keep your copy on GitHub (this fork)

This workspace is maintained at:

**https://github.com/harry934/ESP32-WiFi-Phisher**

Upstream original project:

**https://github.com/Alexxdal/ESP32WifiPhisher**

To pull upstream improvements later:

```bash
git fetch upstream
git merge upstream/master
```

(Use `upstream` only if you added the original repo as remote `upstream` — see root README.)

---

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| No USB serial port | Different data cable; install CP210x/CH340 driver on Windows; `dmesg` on Linux after plugging in |
| `Permission denied` on Linux | `sudo usermod -aG dialout $USER` then log out/in; or temporary `sudo chmod a+rw /dev/ttyACM0` |
| Upload timeout | Boot mode (BOOT + RESET); lower upload speed in `platformio.ini` if needed |
| Admin page blank / 404 | Run **Upload Filesystem Image** (`uploadfs`) again |
| Wrong chip errors | Confirm environment is **`esp32s2`**, not S3/C3 |
| Build fails first time | Wait for PlatformIO to finish downloading; check internet; run `pio run -e esp32s2` again |

---

## Legal and ethics (required reading)

- Only test **your own** lab network, or systems where you have **explicit written authorization**.
- Capturing credentials or disrupting Wi-Fi without permission is illegal in most countries.
- This guide and project are for **education and authorized security research**.

See [README — Disclaimer](../README.md#disclaimer).

---

## Quick command cheat sheet

```bash
# Build
pio run -e esp32s2

# Flash firmware
pio run -e esp32s2 -t upload

# Flash web UI / SPIFFS
pio run -e esp32s2 -t uploadfs

# Serial log
pio device monitor -e esp32s2
```

---

## What to learn next

1. Read the full [README](../README.md) feature list.
2. Practice in a **home lab**: one spare router + one test phone, no public networks.
3. Study the papers linked under **Further Reading** in the README.

If you get stuck, open an issue on **harry934/ESP32-WiFi-Phisher** with your board model, OS, and the exact error text from Build or Upload.