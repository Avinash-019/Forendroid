# ForenDroid

**Android Security Auditor**  
**Non-destructive • Read-only • Professional Grade**

---

## ⚠️ Disclaimer

**FOR AUTHORIZED USE ONLY**

ForenDroid is a comprehensive, non-destructive, read-only security audit tool for Android devices connected via ADB. It detects malicious apps, suspicious settings, rootkits, spyware indicators, hidden files, network anomalies, and more.

Use only on devices you own or have explicit written permission to assess. The authors are not responsible for misuse.

---

## 📋 Features

### 🔍 Device Information Collection

- Full system properties (`getprop`)
- Build fingerprint, security patch level
- Verified boot state, SELinux status
- Encryption state (FBE/FDE)
- Kernel version, hardware info

---

### 🛡️ Root & Compromise Detection

- su binary detection – 8+ common paths  
- Magisk detection – CLI version + `/data/adb` artifacts  
- SuperSU detection – daemonsu, superuser.apk  
- Frida server detection – running process check  
- System RW mount detection  
- SELinux permissive mode detection  
- Test-keys ROM detection  
- ADB root detection  

---

### 📱 Package Analysis (40+ Suspicious Permissions)

- Stalkerware/Spyware database – mSpy, FlexiSPY, Cerberus, TheTruthSpy, etc.  
- RAT detection – Metasploit, cSploit, Drozer, AndroRAT  
- Root tool detection – KingRoot, KingoRoot, Framaroot  

#### Permission Audit

- `SYSTEM_ALERT_WINDOW` – overlay attacks  
- `BIND_ACCESSIBILITY_SERVICE` – keyloggers/screen readers  
- `REQUEST_INSTALL_PACKAGES` – silent installs  
- `READ_SMS` / `SEND_SMS` – SMS intercept  
- `PROCESS_OUTGOING_CALLS` – call interception  
- `RECORD_AUDIO` / `CAMERA` – spyware indicators  
- `BIND_DEVICE_ADMIN` – device takeover  
- `INJECT_EVENTS` – key injection  

#### Additional Checks

- Hidden app detection (no launcher icon)  
- Sideload detection (non-Play Store installers)  
- Boot receiver detection (auto-start on boot)  
- Device admin detection  
- Accessibility service detection  
- Notification listener detection  

---

### 🌐 Network Analysis

- Active TCP/UDP connections (`netstat` / `ss`)  
- External C2 connection detection  
- Suspicious iptables rules (REDIRECT/DNAT)  
- VPN/tunnel interface detection (tun/ppp)  
- DNS server configuration  
- WiFi SSID/BSSID extraction  

---

### 🔬 Filesystem Artifacts

- Suspicious file paths scan (15+ locations)  
- `/data/local/tmp` analysis (common dropper location)  
- Stray APK detection in tmp/sdcard/cache  
- Hidden directory enumeration  
- World-writable file detection  

---

### 📊 Security Settings Audit

- ADB enabled status  
- Developer options status  
- Unknown sources (sideloading)  
- Play Protect / package verifier  
- Mock location detection  
- Stay awake setting  
- Always-on VPN configuration  
- Accessibility services enumeration  
- Active device administrators  

---

### 📝 Runtime Analysis

- Running process enumeration  
- Suspicious process detection (frida, gdbserver, tcpdump, nmap, strace)  
- ADB root process detection  

#### Logcat Anomaly Scan (10+ Patterns)

- root/su/magisk indicators  
- frida/objection detection  
- keylogger/key injection  
- overlay attacks  
- accessibility abuse  
- device admin activation  
- APK installation  
- SMS/call interception  
- audio/camera recording  
- clipboard access  
- data exfiltration patterns  

---

### 📈 Additional Checks

- SMS/Call analysis – default SMS app, call forwarding detection  
- Battery & Wakelocks – background activity detection  
- Accounts & Sync – account types enumeration  
- Clipboard access – logcat-based detection  
- Encryption status – FBE/FDE verification  
- Recent APK installs – timeline analysis  

---

### 📄 Reporting

- JSON output – machine-readable, comprehensive  
- Text report – human-readable, sectioned  
- Risk scoring – 0–100 weighted score  
- Verdict – CRITICAL / HIGH / MEDIUM / LOW / CLEAN  

---

## 📦 Requirements

- Python 3.8+  
- Android Platform Tools (ADB) in PATH  
- USB debugging enabled on target device  
- Device authorized for ADB connection  
