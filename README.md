# Lab Attendance System (RFID + Face Recognition)

An attendance system for a lab/classroom. The Arduino unit logs attendance via **RFID cards**, shows status on an LCD, and sends **SMS** notifications over GSM — complementing a face-recognition step for identity verification.

---

## What it does

- **RFID check-in** — reads member/student cards with an MFRC522 reader to mark attendance.
- **Display** — shows prompts and confirmation on an I²C LCD.
- **Notifications** — sends **SMS** over a GSM module (e.g. to confirm or alert).
- Designed to work alongside a **face-recognition** step (typically run on a paired PC/camera) for stronger identity verification than a card alone.

## Hardware

| Component | Detail |
|-----------|--------|
| MCU | Arduino (Uno/Nano-class) |
| RFID | MFRC522 / RC522 over SPI |
| Display | I²C LCD |
| Comms | GSM module (SoftwareSerial, RX `D6` / TX `D7`) |

## Libraries

`MFRC522`, `RFID`, `SPI`, `Wire`, `LiquidCrystal_I2C`, `SoftwareSerial`.

## Project structure

```
LabAttendanceSystem_FaceRecognition.ino   Firmware: RFID attendance, LCD, GSM SMS
```

## Getting started

1. Open `LabAttendanceSystem_FaceRecognition.ino` in the Arduino IDE.
2. Install the libraries above.
3. Wire the RC522 reader (SPI), the LCD, and the GSM module per the pins above.
4. Set the SMS recipient number, enroll the card UIDs, and upload.

## Notes

- RFID UIDs are easily cloned; the **face-recognition** step is what raises confidence that the right person is present — keep both in the loop for real attendance integrity.
- Keep any GSM recipient numbers / SIM details out of public commits if sensitive.

---

© MwarandusLab. All rights reserved.
