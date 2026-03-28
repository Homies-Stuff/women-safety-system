# WOMEN SAFETY SYSTEM

## Index / Table of Contents

1. **Project Overview**
2. **Complete Component List**
3. **Step-by-Step Development Process**
4. **Block Diagram & Flowcharts**
5. **Final Prototype Demonstration**
6. **Beginner-Friendly Explanation**
7. **Resources & References**
8. **Timeline & Effort**

---

## 1. Project Overview

The **Women Safety System** is a compact wearable panic-button device built on ESP32 with GPS and GSM. A single button press sends an SOS SMS containing a live Google Maps link to up to 3 pre-configured emergency contacts and places an automatic voice call. An MPU6050 IMU enables automatic fall detection, triggering alerts even without button press.

### 1.1 Problem Statement

- Women in distress often cannot unlock phones, open apps, or make calls under threat.
- Emergency contacts and police don't know the victim's location when alerted.
- Existing apps require network and unlocked phone access — too slow in real emergencies.
- No affordable wearable hardware solution exists for rural or low-income users.

### 1.2 Target Users

- College students commuting alone, especially at night.
- Women in physically unsafe work environments.
- Senior citizens living alone.
- Schools and NGOs wanting to deploy safety devices at scale.

### 1.3 Main Features

1. **One-press SOS** — single button sends GPS link SMS to 3 contacts.
2. **Automatic voice call** — calls contact #1 after SMS.
3. **Fall detection** — MPU6050 detects sudden fall + impact pattern; auto-triggers alert.
4. **Local alarm** — 85 dB piezo buzzer deters attackers.
5. **Battery-backed** — 3.7V LiPo with TP4056 USB charging; operates 8–12 hours per charge.

### 1.4 Inspiration and Motivation

High-profile incidents of violence against women across India and globally have driven demand for affordable, hardware-level personal safety devices. Existing smartwatches are expensive and rely on smartphones. This project targets a sub-₹2,500 wearable that works with any 2G SIM — no smartphone needed.

---

## 2. Complete Component List

### 2.1 Hardware Components

- 1× ESP32 Dev Board (or Arduino Nano + separate Bluetooth for app integration)
- 1× NEO-6M GPS Module
- 1× SIM800L GSM Module (with SIM card, 2G network)
- 1× MPU6050 IMU (accelerometer + gyroscope, I2C)
- 1× TP4056 LiPo Charging Module (micro-USB input)
- 1× 3.7V LiPo Battery 1000 mAh
- 1× Tactile Push Button (momentary, 6mm)
- 1× Piezo Buzzer (85 dB, 5V)
- 1× LED (power/status indicator)
- 3D-printed or compact plastic wristband/keychain enclosure

### 2.2 Software and Libraries

- **Arduino IDE 2.x**
- **TinyGPS++ (v1.0.x)** — GPS NMEA parsing
- **Wire.h** (built-in) — I2C for MPU6050
- **MPU6050_light** library — simplified IMU reading
- **SoftwareSerial** — UART for SIM800L and GPS on ESP32
- Optional: MIT App Inventor (companion Android app for config)

### 2.3 Tools and Equipment

- Soldering iron + solder
- Multimeter (battery voltage check, continuity)
- Hot glue gun (enclosure assembly)
- Wire stripper, small pliers
- 3D printer or craft knife for enclosure

### 2.4 Estimated Cost Breakdown (INR)

| Item | Qty | Approx. Cost (₹) |
|------|-----|-----------------|
| ESP32 Dev Board | 1 | 400 |
| NEO-6M GPS Module | 1 | 450 |
| SIM800L GSM Module | 1 | 500 |
| MPU6050 IMU | 1 | 150 |
| TP4056 LiPo Charger | 1 | 60 |
| 3.7V LiPo 1000 mAh | 1 | 250 |
| Piezo Buzzer | 1 | 40 |
| Tactile Button + LED | — | 30 |
| 3D-printed enclosure | 1 | 300 |
| Misc wires + connectors | — | 130 |
| **Estimated Total** | | **≈ ₹2,310** |

---

## 3. Step-by-Step Development Process

### 3.1 Phase 1 — Planning & Research (Week 1)

**How the idea was researched:**
- Searched "women safety device Arduino GPS GSM", "wearable SOS button IoT", "fall detection MPU6050."
- Reviewed academic papers on IoT-based personal safety systems and existing commercial products.
- Identified key requirement: must work without smartphone, must be small, must be single-button.

**Existing solutions studied:**
- Smartphone apps (Shake2Safety, bSafe) — require unlocked phone.
- Commercial GPS trackers — expensive, no direct SOS call feature.
- Arduino-based projects with basic button + SMS — lack fall detection and GPS.

**Initial block diagram:**
- Button/IMU → ESP32 → GPS (get coordinates) → SIM800L → SMS + Call

### 3.2 Phase 2 — Component Selection (Week 1–2)

**Why each component was chosen:**
- **ESP32** — has enough GPIO for GPS + GSM + IMU, WiFi for future OTA config updates.
- **NEO-6M GPS** — most affordable GPS module with reliable NMEA output and TinyGPS++ support.
- **SIM800L** — supports SMS and voice calls with 2G; widely documented AT command set.
- **MPU6050** — I2C IMU; delivers 3-axis acceleration needed for fall detection algorithm.
- **TP4056** — provides safe LiPo charging via USB, overcharge/over-discharge protection.

**Alternatives considered:**
- SIM7600 (4G) — too expensive for student budget; SIM800L 2G sufficient for SMS/calls.
- ADXL345 instead of MPU6050 — MPU6050 preferred for gyroscope data in fall algorithm.
- GPS module with SIM868 combo — would simplify wiring but harder to source locally.

### 3.3 Phase 3 — Circuit Design (Week 2–3)

**Pin Connections:**

ESP32 → NEO-6M GPS:
- GPS TX → ESP32 GPIO16 (RX2)
- GPS RX → ESP32 GPIO17 (TX2)
- GPS VCC → 3.3V, GND → GND

ESP32 → SIM800L:
- SIM800L TX → ESP32 GPIO26
- SIM800L RX → ESP32 GPIO27 (through 1kΩ + 2kΩ divider → 3.3V safe)
- SIM800L VCC → 4.0V separate supply (2A capable), GND common

ESP32 → MPU6050 (I2C):
- SDA → GPIO21, SCL → GPIO22, VCC → 3.3V, GND → GND

Button → GPIO4 (INPUT_PULLUP; LOW when pressed)
Buzzer → GPIO5 (via NPN transistor for 5V drive)
LED → GPIO2 via 220Ω resistor

**Mistakes and fixes:**
- GPS signal weak indoors → tested outdoors; added 15 cm wire antenna.
- SIM800L drew too much current from ESP32 3.3V → separate 4V supply fixed stability.
- MPU6050 I2C address conflict → confirmed AD0 pin at GND (address 0x68).

### 3.4 Phase 4 — Coding & Programming (Week 3–4)

**Button SOS Logic:**
```
Button pressed (LOW) for > 500ms → debounce confirmed
→ Read GPS coordinates (wait up to 10s for valid fix)
→ Build SMS: "HELP! Location: https://maps.google.com/?q=LAT,LON"
→ Send SMS to contact1, contact2, contact3 via SIM800L
→ Place voice call to contact1 (ring 20s)
→ Activate buzzer for 5s
```

**Fall Detection Algorithm:**
```
Read MPU6050 accel every 50ms (20 Hz)
Compute total acceleration magnitude: a = √(ax² + ay² + az²)
Phase 1 – Free fall detection: a < 0.3g for > 100ms → fall_start = true
Phase 2 – Impact detection: a > 2.5g within 500ms of fall_start → FALL CONFIRMED
→ Trigger same SOS routine as button press
```

**Individual test sketches:**
- GPS serial monitor test (print raw NMEA strings)
- SIM800L AT command test (AT → OK, AT+CSQ, send test SMS)
- MPU6050 raw data monitor (print ax, ay, az to Serial)
- Button debounce test (LED toggle on confirmed press)

**Debugging issues:**
- GPS timeout if no fix in 10s → send SMS with "Location unavailable" message so alert still goes.
- SIM800L occasionally unresponsive after power-up → add 3s delay + retry init AT command.

### 3.5 Phase 5 — Assembly & Integration (Week 4–5)

- ESP32 + TP4056 + LiPo soldered on small 4×4 cm perfboard.
- SIM800L and GPS modules connected via short flexible jumper wires.
- Button mounted through enclosure lid; buzzer through side wall hole.
- LiPo taped to bottom of enclosure with double-sided foam tape.
- All internal wire joints heat-shrunk; hot glue applied at enclosure cable exits.
- Final dimensions: ~7×5×2.5 cm (keychain size possible with smaller LiPo).

### 3.6 Phase 6 — Testing & Refinement (Week 5–6)

**Tests:**
1. Button press → SMS received by all 3 contacts with valid Maps link ✓
2. Button press → voice call placed to contact #1 ✓
3. Fall simulation (drop device onto cushion from 80 cm) → alert triggered ✓
4. GPS accuracy check: compared link to actual location → within 5 m ✓

**Issues fixed:**
- Fall detection too sensitive (bag dropping triggered it) → raised free-fall threshold to 0.4g, impact to 2.8g.
- SMS link had wrong format → switched to `https://maps.google.com/?q=` prefix; tested on Android + iOS.
- Buzzer too quiet inside enclosure → drilled additional 4 mm holes on enclosure top.

---

## 4. Block Diagram & Flowcharts

```
┌──────────────────────────────────────────────────┐
│               WOMEN SAFETY DEVICE                │
│                                                  │
│  [Panic Button] ──────────────────┐              │
│  [MPU6050 Fall Detection] ────────┤──> ESP32     │
│                                   │       │      │
│                          ┌────────┘       │      │
│                          │                │      │
│                   [Buzzer ON]     ┌───────┘      │
│                                  │               │
│                           [NEO-6M GPS]           │
│                                  │               │
│                          Get Lat, Lon            │
│                                  │               │
│                           [SIM800L GSM]          │
│                          /              \        │
│                    SMS ×3          Voice Call ×1 │
│               (Maps link)         (Contact #1)   │
└──────────────────────────────────────────────────┘

FALL DETECTION FLOWCHART:
Read MPU6050 (20 Hz)
  → accel < 0.4g for 100ms? → YES → Set fall_flag
  → fall_flag AND accel > 2.8g within 500ms? → YES → TRIGGER SOS
  → Else → Reset, continue monitoring

SOS ROUTINE:
  Start → Activate Buzzer
  → Read GPS (timeout 10s)
  → Build SMS with Maps link
  → Send SMS to Contact 1, 2, 3
  → Place call to Contact 1 (20s)
  → End
```

---

## 5. Final Prototype Demonstration

**Normal operation:** Device powered on, GPS acquires fix in ~60s (outdoor), status LED blinks slowly.

**Emergency button press:**
1. User presses button for 0.5s → buzzer beeps once (confirmation).
2. GPS coordinates read → SMS sent to 3 contacts: *"HELP! I need assistance. Location: https://maps.google.com/?q=17.3850,78.4867"*
3. Voice call placed to contact #1; rings for 20 seconds.
4. Buzzer sounds for 5 seconds as local alarm.

**Limitations:**
- SIM800L requires 2G network; may not work in areas where 2G is discontinued.
- GPS fix can take 1–2 minutes in urban canyons.
- Battery lasts 8–12 hours on standby; shorter with frequent GPS polling.

**Version 2.0 Plans:**
- Add ESP32 WiFi for WhatsApp alerts via Twilio API.
- Integrate heart rate sensor (MAX30102) for panic detection via elevated BPM.
- Smartphone companion app via BLE for quick contact configuration.
- Reduce form factor with custom PCB and 3D-printed wristband shell.

---

## 6. Beginner-Friendly Explanation

**GPS Module** — Like your phone's maps feature; this chip receives signals from satellites and calculates your exact latitude and longitude on Earth.

**GSM Module (SIM800L)** — A tiny mobile phone inside your project; uses a regular SIM card to send text messages and make calls.

**IMU / MPU6050** — Contains tiny sensors (like tiny balls on springs) that measure how fast you're moving in each direction; used to detect a sudden fall.

**Pull-up Resistor** — Ensures a button pin reads HIGH (1) when not pressed; pressing connects it to GND so it reads LOW (0).

**AT Commands** — Simple text commands sent to the SIM800L like "AT+CMGS" to send an SMS, similar to how you'd text from a feature phone menu.

---

## 7. Resources & References

- LastMinuteEngineers — SIM800L SMS & Call Tutorial: https://lastminuteengineers.com/sim800l-gsm-module-arduino-tutorial
- Random Nerd Tutorials — NEO-6M GPS with Arduino: https://randomnerdtutorials.com/guide-to-neo-6m-gps-module-with-arduino
- Instructables — Women Safety Device with GPS: https://www.instructables.com/Women-Safety-Device-With-GPS-Tracking/
- MPU6050 Fall Detection — Arduino Forum: https://forum.arduino.cc/t/fall-detection-using-mpu6050/
- TP4056 LiPo Charging Guide: https://lastminuteengineers.com/tp4056-lithium-ion-battery-charger-tutorial/
- MIT App Inventor (free app builder): https://appinventor.mit.edu/

---

## 8. Timeline & Effort

| Phase | Activity | Hours |
|-------|----------|-------|
| Week 1 | Research, design, requirement list | 8–10 |
| Week 1–2 | Component ordering, schematic | 4–5 |
| Week 2–3 | Breadboard circuit, individual module tests | 10–12 |
| Week 3–4 | Full code, fall detection, SMS/call integration | 15–18 |
| Week 4–5 | Assembly in enclosure, field test | 8–10 |
| Week 5–6 | Threshold tuning, reliability testing, documentation | 10–12 |

**Total estimated effort: 55–67 hours across 6 weeks**
