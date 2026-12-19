# Portable ESP32 Wi-Fi Security Scanner

**By:** Seidu Yusif 
**Class:** CSN150
**Date:** December 19, 2026

---

## What This Project Is

For my cybersecurity final project, I built a small, low-cost Wi-Fi security scanner using an **AI Thinker ESP32-CAM** chip plugged into my Linux Mint laptop. Think of it like a door-lock checker for Wi-Fi. Every five seconds, it listens to nearby 2.4 GHz Wi-Fi signals and tells me in plain English whether each network uses a strong lock, an old weak lock, or no lock at all.

- **Problem it solves:** Many home, small-office, and smart-home (IoT) devices still use weak, outdated, or completely open Wi-Fi settings, which leaves people exposed to snooping and unwanted access.
- **Security function:** Passive wireless network monitoring and auditing. It checks each network's name, signal strength (in dBm), radio channel, and encryption type, then gives it a simple risk rating.
- **Safe and ethical testing:** This tool only listens passively—I never connected to, interfered with, or attacked anyone else's Wi-Fi. My live test focused on my own personal hotspot, and I blocked out all neighboring Wi-Fi names in my screenshots to protect people's privacy.

---

## What I Used

- **Hardware:** One AI Thinker ESP32-CAM board (using only its built-in Wi-Fi radio, not the camera lens), one data-transfer USB cable, and my laptop running Linux Mint.
- **Software:** Arduino IDE 2.3.11 with the free **esp32 by Espressif Systems** board package.
- **Board Package Link:** https://espressif.github.io/arduino-esp32/package_esp32_index.json
- **Scanner File:** `esp32_wifi_scanner.ino` (included in this repository)
- **Video Demo (3–5 minutes):** https://youtu.be/qfTO3VZ7D_g
- **5-Slide Presentation:** https://docs.google.com/presentation/d/1kZK8mM2M_hupwdIEe6teYFnHVOf-gz_FZhu4L_omQgQ/edit?usp=sharing

---

## Step-by-Step Setup Instructions (Linux Mint)

1. **Plug in the board:** Connect the ESP32-CAM to the laptop using a data-transfer USB cable (not a charging-only cable) and check in Terminal that Linux detects it as `/dev/ttyUSB0`. *(If Arduino IDE ever says permission is denied on that port, add your user to the serial `dialout` group and log out and back in.)*
2. **Add ESP32 support in Arduino IDE:** Open **File → Preferences**, paste the Espressif Board Package link above into **Additional Boards Manager URLs**, and click **OK**. Then open **Tools → Board → Boards Manager**, search for **esp32**, and install **esp32 by Espressif Systems**.
3. **Choose the board and port:** Under **Tools → Board → esp32**, select **AI Thinker ESP32-CAM**. Under **Tools → Port**, select **`/dev/ttyUSB0`**.
4. **Upload the scanner:** Open `esp32_wifi_scanner.ino` from this repository and click the **Upload** arrow. Wait until it finishes verifying the upload and resets the board.
5. **Turn on your hotspot and watch results:** Enable a **2.4 GHz** personal hotspot on your phone (on iPhone, turn on *Maximize Compatibility*; on Android, pick the 2.4 GHz band). Open **Tools → Serial Monitor**, set the speed dropdown to **115200 baud**, and watch scan results refresh every five seconds.

### How the Risk Ratings Work

- **OPEN (HIGH RISK - Unencrypted):** No password lock at all.
- **WEP (HIGH RISK - Easily Cracked):** Very old lock that can be broken easily.
- **WPA (MEDIUM RISK - Outdated):** Older lock that should be upgraded.
- **WPA2 (SECURE - Standard):** Solid standard lock for most networks.
- **WPA3 (VERY SECURE - Modern):** Newest and strongest standard lock.
- **ENTERPRISE / OTHER:** Managed work or school-style network security.

---

## What I Found

Each line printed by the scanner shows the network name, signal strength (closer to 0 means closer and stronger), radio channel, and lock rating.

- **My home network:** Listed at **-62 dBm** on **channel 11** with **WPA2 (SECURE - Standard)** *(name redacted for privacy)*.
- **Nearby 2.4 GHz networks:** In one scan cycle, the chip picked up **12 networks** total:
  - **9 networks** using **WPA2 (SECURE - Standard)**, from **-58 dBm to -79 dBm** on channels 1, 6, and 11.
  - **2 networks** using **WPA3 (VERY SECURE - Modern)**, at **-61 dBm** (channel 1) and **-94 dBm** (channel 9).
- **Real high-risk catch:** **1 smart-home network** on **channel 1 at -83 dBm** showed up as **OPEN (HIGH RISK - Unencrypted)**, proving the scanner catches real unencrypted devices automatically.

**Main security takeaway:** Keep your Wi-Fi set to **WPA2 or WPA3**, turn off open or WEP access, and double-check smart-home gadgets so they do not leave unlocked setup networks broadcasting.

---

## Challenges I Ran Into & How I Fixed Them

- **Matching the right board profile:** Most beginner guides tell you to pick a standard ESP32 board, but mine is an ESP32-CAM. Selecting **AI Thinker ESP32-CAM** matched my exact hardware before uploading.
- **Checking the USB connection on Linux Mint:** When checking the board in Terminal, I accidentally typed `isusb` instead of `lsusb` and saw a message that `/dev/ttyACM*` did not exist. Checking the port list showed the laptop had already detected my board at **`/dev/ttyUSB0`** with a working data cable.
- **Keeping output readable:** The board and Serial Monitor must use the same speed (**115200 baud**), or the text looks blank or scrambled. I also widened the Arduino IDE window so the right edge of the risk labels would not get cut off.
- **2.4 GHz limit:** The ESP32-CAM only scans 2.4 GHz Wi-Fi, so a hotspot broadcasting on 5 GHz only will not appear unless switched to 2.4 GHz mode.
- **Protecting privacy:** I left out old test sketches containing personal Wi-Fi details and blocked out every neighboring Wi-Fi name in my scan screenshot before posting publicly.

---

## Photos & Screenshots

<img width="960" height="1153" alt="b" src="https://github.com/user-attachments/assets/446d0a79-9aa4-4653-b743-f1f567387304" />
<img width="960" height="1153" alt="a" src="https://github.com/user-attachments/assets/4c661a0b-19a1-4fc0-b15e-5874de23bf0a" />


### Hardware Setup
![Hardware Setup](images/hardware_setup.jpg)

### Arduino IDE Board, Port & Verified Upload
![Arduino IDE Settings](images/arduino_settings.png)

### Live Serial Monitor Output (Neighboring Networks Redacted)
![Serial Monitor Output](images/serial_monitor_output.png)
