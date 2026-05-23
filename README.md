# ESP32 Evil Twin WiFi Handshake Capture Tool

A powerful WiFi security testing tool for ESP32 that performs Evil Twin attacks, captures WPA/WPA2 handshakes, and outputs them in hashcat-ready format for offline password cracking.

![ESP32](https://img.shields.io/badge/ESP32-WROOM-blue)
![License](https://img.shields.io/badge/license-Educational-green)
![Arduino](https://img.shields.io/badge/Arduino-Compatible-teal)

---

## 🚀 Features

- ✅ **Automatic Evil Twin Attack** - Creates fake AP with target network's SSID
- ✅ **Deauthentication Attack** - Forces clients to disconnect and reconnect
- ✅ **WPA/WPA2 Handshake Capture** - Captures 4-way EAPOL handshake
- ✅ **Hashcat HC22000 Format** - Direct output for hashcat (no conversion needed)
- ✅ **Serial Monitor Control** - Complete control via simple commands
- ✅ **Auto-Stop After Capture** - Automatically stops attack when handshake is captured
- ✅ **Password Protected Control** - Secure control WiFi access
- ✅ **Real-time Monitoring** - See all packets and status in real-time

---

## ⚠️ Legal Disclaimer

**FOR EDUCATIONAL AND AUTHORIZED TESTING ONLY**

This tool is designed for:
- Security research and education
- Testing your own networks
- Authorized penetration testing with written permission

**Unauthorized use is illegal.** Using this tool on networks you don't own or without explicit permission is a criminal offense in most jurisdictions. The authors are not responsible for misuse.

---

## 🛠️ Hardware Requirements

- **ESP32 Development Board** (ESP32-WROOM recommended)
- USB cable for programming and serial communication
- Computer with Arduino IDE

**Tested on:**
- ESP32-WROOM-32
- ESP32-DevKitC
- ESP32-WROVER

---

## 📦 Installation

### 1. Install Arduino IDE
Download from: https://www.arduino.cc/en/software

### 2. Install ESP32 Board Support
1. Open Arduino IDE
2. Go to **File → Preferences**
3. Add to "Additional Board Manager URLs":
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Go to **Tools → Board → Boards Manager**
5. Search for "ESP32" and install **"ESP32 by Espressif Systems"**

### 3. Upload the Code
1. Open `NetworkDeAuth.ino` in Arduino IDE
2. Select your board: **Tools → Board → ESP32 Arduino → ESP32 Dev Module**
3. Select your COM port: **Tools → Port → (your ESP32 port)**
4. Click **Upload** button
5. Wait for "Done uploading" message

### 4. Open Serial Monitor
1. Go to **Tools → Serial Monitor**
2. Set baud rate to **115200**
3. You should see the welcome screen

---

## 🎮 Usage

### Quick Start

```
1. Open Serial Monitor (115200 baud)
2. Type: scan
3. Type: select 3  (select network #3)
4. Type: start MyPassword123  (set fake AP password)
5. Wait for handshake capture
6. Copy hashcat format output
7. Crack with hashcat
```

### Serial Commands

| Command | Description |
|---------|-------------|
| `scan` | Scan for nearby WiFi networks |
| `list` | Display all scanned networks |
| `select <n>` | Select target network by number |
| `start <password>` | Start Evil Twin attack (auto-deauth) |
| `stop` | Stop Evil Twin and deauth |
| `deauth off` | Stop deauth only (keep Evil Twin) |
| `status` | Show current attack status |
| `help` | Display command menu |

### Control WiFi

When ESP32 boots, it creates a control WiFi:
- **SSID:** `ESP_Control`
- **Password:** `esp32pass`

You can connect to this WiFi or use Serial Monitor for control.

---

## 📖 How It Works

### Attack Flow

```
1. ESP32 scans for WiFi networks
2. You select a target network
3. ESP32 creates fake AP with same SSID + your password
4. ESP32 sends deauth packets to real AP
5. Clients disconnect from real network
6. Clients connect to your fake AP
7. WPA handshake is captured during connection
8. Handshake is formatted for hashcat
9. Attack stops automatically
```

### Technical Details

**Evil Twin Attack:**
- Creates Access Point with identical SSID as target
- Uses same channel as target network
- Victims see two networks with same name

**Deauthentication:**
- Sends 802.11 deauth frames to broadcast address
- Forces all clients to disconnect from real AP
- Clients automatically try to reconnect

**Handshake Capture:**
- Enables promiscuous mode on ESP32
- Captures EAPOL packets (4-way handshake)
- Extracts: ANonce, SNonce, MIC, MAC addresses
- Formats data for hashcat HC22000

---

## 🔓 Cracking the Password

### Step 1: Capture Handshake

Run the attack and wait for this output:

```
╔════════════════════════════════════════╗
║      HASHCAT HC22000 FORMAT           ║
╚════════════════════════════════════════╝

WPA*02*a1b2c3d4e5f6...*aabbccddeeff*112233445566*...
```

### Step 2: Save to File

Copy the `WPA*02*...` line and save to a file:

```bash
echo "WPA*02*a1b2c3d4e5f6..." > hash.hc22000
```

### Step 3: Run Hashcat

```bash
hashcat -m 22000 hash.hc22000 rockyou.txt
```

**Hashcat Options:**
- `-m 22000` - WPA-PBKDF2-PMKID+EAPOL mode
- `-w 3` - Workload profile (higher = faster)
- `--force` - Force run even with warnings
- `-a 0` - Dictionary attack (default)

**Example with options:**
```bash
hashcat -m 22000 hash.hc22000 rockyou.txt -w 3 --force
```

### Step 4: View Results

When cracked, hashcat will show:
```
WPA*02*...:MySecretPassword123
```

**Get wordlists:**
- `rockyou.txt` - 14M passwords: https://github.com/brannondorsey/naive-hashcat/releases
- `crackstation.txt` - 1.5B passwords: https://crackstation.net/crackstation-wordlist-password-cracking-dictionary.htm

---

## 📊 Example Session

```
========================================
  ESP32 Evil Twin Handshake Capture
========================================
Control WiFi: ESP_Control
Password: esp32pass

> scan
Found 8 networks:

No. | SSID              | Channel | BSSID             | Signal
----+-------------------+---------+-------------------+--------
 0  | HomeWiFi          |       6 | aa:bb:cc:dd:ee:ff | -45 dBm
 1  | OfficeNet         |      11 | 11:22:33:44:55:66 | -67 dBm
 2  | Guest_Network     |       1 | 99:88:77:66:55:44 | -52 dBm

> select 0
Selected network: HomeWiFi (CH: 6)

> start TestPass123

>>> Starting Evil Twin Attack <<<
Target SSID: HomeWiFi
Fake AP Password: TestPass123

✓ Evil Twin Active!
✓ Handshake capture enabled
✓ Deauth attack started automatically!

Kicking clients off real network...
Waiting for victims to connect to fake AP...

!!! CLIENT CONNECTED TO EVIL TWIN !!!
Client MAC: 12:34:56:78:9a:bc
Waiting for handshake...

╔════════════════════════════════════════╗
║     EAPOL HANDSHAKE PACKET FOUND!     ║
╚════════════════════════════════════════╝
✓ Message 1 (AP → Client) - ANonce extracted
✓ Message 2 (Client → AP) - SNonce & MIC extracted
✓ Message 3 (AP → Client)
✓ Message 4 (Client → AP)

╔════════════════════════════════════════╗
║  ✓✓✓ COMPLETE HANDSHAKE CAPTURED! ✓✓✓ ║
╚════════════════════════════════════════╝

╔════════════════════════════════════════╗
║      HASHCAT HC22000 FORMAT           ║
╚════════════════════════════════════════╝

WPA*02*a1b2c3d4e5f6...*aabbccddeeff*...

>>> AUTO-STOPPING ATTACK <<<
✓ Attack stopped automatically
✓ Back to control mode
```

---

## 🔧 Troubleshooting

### Deauth Not Working

**Problem:** Clients don't disconnect from real network

**Solutions:**
- Some devices ignore deauth packets (802.11w protection)
- Try multiple times - some clients take longer
- Modern routers may have deauth protection enabled
- The code includes a bypass for ESP32 restrictions

### No Handshake Captured

**Problem:** Evil Twin active but no handshake

**Solutions:**
- Ensure clients are actually connecting to your fake AP
- Check that fake AP password is at least 8 characters
- Verify you're on the same channel as target
- Some devices cache passwords and won't reconnect

### Compilation Errors

**Problem:** Code won't compile

**Solutions:**
- Ensure ESP32 board support is installed (version 2.0.0+)
- Select correct board: ESP32 Dev Module
- Update Arduino IDE to latest version
- Check all libraries are installed

### Serial Monitor Shows Garbage

**Problem:** Unreadable characters in Serial Monitor

**Solutions:**
- Set baud rate to **115200**
- Check "Both NL & CR" in line ending dropdown
- Try different USB cable
- Reset ESP32 and reopen Serial Monitor

---

## 🎯 Tips for Success

### Maximize Handshake Capture Rate

1. **Choose busy networks** - More clients = more chances
2. **Use strong deauth** - Code sends packets every 1 second
3. **Be patient** - Some clients take 30+ seconds to reconnect
4. **Same channel** - Always match target network's channel
5. **Close proximity** - Be near the target AP

### Optimize Hashcat Cracking

1. **Use GPU** - 100x faster than CPU
2. **Start with common passwords** - Try `rockyou.txt` first
3. **Use rules** - Hashcat rules multiply wordlist effectiveness
4. **Mask attacks** - If you know password pattern (e.g., 8 digits)
5. **Hybrid attacks** - Combine wordlist + mask

**Example mask attack (8 digits):**
```bash
hashcat -m 22000 hash.hc22000 -a 3 ?d?d?d?d?d?d?d?d
```

---

## 🔬 Advanced Usage

### Custom Deauth Interval

Edit line 485 in code:
```cpp
if (deauthing_active && millis() - deauth_now >= 1000) {  // Change 1000 to desired ms
```

### Change Control WiFi Credentials

Edit lines 35-36:
```cpp
#define CONTROL_SSID "ESP_Control"      // Change SSID
#define CONTROL_PASSWORD "esp32pass"    // Change password
```

### Disable Auto-Stop

Comment out lines 195-213 to keep attack running after handshake capture.

---

## 📚 Technical Specifications

**WiFi Standards:**
- 802.11 b/g/n
- 2.4 GHz only (ESP32 limitation)
- Channels 1-13

**Supported Security:**
- WPA-PSK (TKIP)
- WPA2-PSK (CCMP)
- WPA/WPA2 Mixed Mode

**Not Supported:**
- WPA3 (different handshake mechanism)
- WEP (obsolete, different attack method)
- Enterprise (802.1X) networks

**Memory Usage:**
- Flash: ~1.2 MB
- RAM: ~50 KB
- Handshake buffer: 256 bytes

---

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Test thoroughly on real hardware
4. Submit a pull request

**Ideas for contributions:**
- SD card support for saving handshakes
- Web interface for control
- Multiple target support
- WPA3 support (when ESP32 supports it)
- Beacon frame analysis

---

## 📄 License

This project is provided for **educational purposes only** under the MIT License.

**You are responsible for:**
- Obtaining proper authorization before testing
- Complying with local laws and regulations
- Using this tool ethically and legally

**The authors are not liable for:**
- Misuse of this tool
- Legal consequences of unauthorized use
- Damage caused by this software

---

## 🙏 Credits

**Developed for security research and education**

**Based on:**
- ESP32 Arduino Core by Espressif
- WiFi security research community
- Hashcat format specifications

**Special thanks to:**
- ESP32 community for hardware support
- Hashcat team for cracking tools
- Security researchers worldwide

---

## 📞 Support

**Issues?** Open an issue on GitHub

**Questions?** Check the troubleshooting section first

**Security concerns?** Report responsibly

---

## 🔗 Useful Links

- [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [Hashcat Documentation](https://hashcat.net/wiki/)
- [Arduino ESP32 Core](https://github.com/espressif/arduino-esp32)
- [WiFi Security Standards](https://www.wi-fi.org/discover-wi-fi/security)

---

## 📝 Changelog

### Version 1.0.0 (Current)
- ✅ Initial release
- ✅ Evil Twin attack implementation
- ✅ Automatic deauth attack
- ✅ WPA/WPA2 handshake capture
- ✅ Hashcat HC22000 format output
- ✅ Auto-stop after capture
- ✅ Serial monitor control
- ✅ ESP32 WROOM compatibility

---

**Remember: Use responsibly and legally. Happy (ethical) hacking! 🔒**
