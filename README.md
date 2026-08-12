# 🔐 Smart Door Lock System using ESP32

A multi-factor smart door access control system built using **ESP32**. The system provides multiple authentication methods including **Fingerprint, RFID, and Keypad Password**, along with **IoT-based remote monitoring and control using Blynk**.

---

## 🚀 Features

- 🔐 **Multi-Factor Authentication**
  - Fingerprint Authentication using AS608
  - RFID Card Authentication using MFRC522
  - Password Authentication using 4x4 Keypad

- 📱 **IoT Remote Access**
  - Remote door unlock using Blynk
  - Monitor door lock status remotely
  - View access-related information

- 🚨 **Security Features**
  - Failed authentication attempt tracking
  - Intrusion alert after multiple failed attempts

- 🔊 **Local Feedback**
  - OLED display for system status
  - Buzzer feedback for access granted or denied

---

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKit | Main controller with Wi-Fi connectivity |
| AS608 | Fingerprint authentication |
| MFRC522 | RFID card authentication |
| 4x4 Matrix Keypad | Password input |
| OLED SSD1306 | Display system status |
| Relay Module | Controls the solenoid lock |
| 12V Solenoid Lock | Physical door locking mechanism |
| Buzzer | Audio feedback |

---

## 💻 Technologies Used

- ESP32
- Embedded C/C++
- Arduino IDE
- Wi-Fi
- IoT
- Blynk
- UART
- SPI
- I2C

---

## 🔄 Project Development

This project is being developed step by step by first testing individual modules and then integrating them into a complete smart door lock system.

### Development Phases

- [x] Keypad Testing
- [x] RFID Testing
- [x] Fingerprint Enrollment
- [x] Fingerprint Authentication Testing
- [x] Wi-Fi and Blynk Testing
- [ ] Complete Hardware Integration
- [ ] Multi-Factor Authentication Logic
- [ ] IoT Dashboard Integration
- [ ] Final System Testing

---

## 📂 Project Structure

```text
Smart-Door-Lock-ESP32/
│
├── README.md
│
├── src/
│   ├── 01_Keypad_Test/
│   ├── 02_RFID_Test/
│   ├── 03_Fingerprint/
│   ├── 04_Blynk_WiFi_Test/
│   └── 05_Combined_SmartDoorLock/
│
├── docs/
│   ├── Wiring_Guide.md
│   ├── System_Architecture.md
│   └── Project_Report.md
│
└── images/
    ├── circuit_diagram.png
    ├── hardware_setup.jpg
    └── blynk_dashboard.png
