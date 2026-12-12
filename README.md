# ⚡ Embedded Time-Stamped Data Logger PCB

<p align="center">
  <b>Custom MCU-Based Hardware • RTC • EEPROM • Data Logging</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ATmega328P-blue?style=for-the-badge" alt="ATmega328P" />
  <img src="https://img.shields.io/badge/Storage-2%20×%20512KB%20EEPROM-orange?style=for-the-badge" alt="EEPROM" />
  <img src="https://img.shields.io/badge/Timekeeping-DS1337%20RTC-green?style=for-the-badge" alt="DS1337 RTC" />
  <img src="https://img.shields.io/badge/Interfaces-I2C%20%7C%20UART%20%7C%20GPIO-purple?style=for-the-badge" alt="Interfaces" />
</p>

## 🚀 What is this project?

A custom-designed, affordable **embedded data logger PCB** built around the **ATmega328P**. The board is designed to record data with date-and-time information using an onboard **DS1337 Real-Time Clock (RTC)** and **I²C EEPROM storage**.

The idea is simple: keep the timestamp and data storage on the board, without depending on an external SD card. This makes the design useful as a hardware platform for embedded experiments, monitoring projects, and data-acquisition prototypes.

## 📸 PCB Preview

<!-- Add your single PCB/project photo at: assets/data-logger-pcb.jpg -->
<p align="center">
  <img width="480" height="351" alt="PIC" src="https://github.com/user-attachments/assets/9d74dd7c-7c4e-412d-b69c-e5b73578705f" />


## 🔥 What’s on the board?

| Part | Purpose |
|---|---|
| **ATmega328P** | Main microcontroller for controlling the logger |
| **2 × 512 KB I²C EEPROMs** | Non-volatile data storage |
| **DS1337 RTC** | Date and time information for logged records |
| **Battery-backed clock** | Helps retain RTC time when main power is removed |
| **On-board power regulation** | Provides regulated power for the board |
| **I²C, UART and GPIO** | Storage, serial communication, debugging and expansion |

## ⚙️ How it works

1. The **ATmega328P** manages the data-logging operation.
2. The **DS1337 RTC** provides the current date and time.
3. The controller pairs the timestamp with the data being recorded.
4. The data is stored in the onboard **I²C EEPROMs**.
5. **UART, I²C and GPIO** provide interfaces for communication, debugging and connecting additional hardware.

## 💡 Where can it be used?

- 🌡️ Sensor and environmental monitoring prototypes
- 🏭 Industrial monitoring experiments
- 🌐 IoT data-acquisition platforms
- 🎓 Academic and laboratory projects
- 🔬 Embedded systems testing and experimentation

## 🧩 Key highlights

- Custom PCB designed for embedded data logging
- RTC-based date and time stamping
- Onboard EEPROM storage instead of an external SD card
- Battery-backed timekeeping
- Multiple interfaces for expansion and debugging
- Designed with affordability and low-power operation in mind

## 🛠️ Hardware at a glance

```text
             ┌──────────────────────┐
             │      ATmega328P      │
             │    Main Controller  │
             └──────────┬───────────┘
                        │
          ┌─────────────┼─────────────┐
          │             │             │
          ▼             ▼             ▼
   ┌────────────┐ ┌────────────┐ ┌────────────┐
   │  DS1337    │ │ I²C EEPROM │ │ UART / GPIO│
   │    RTC     │ │  Storage   │ │ Interfaces │
   └────────────┘ └────────────┘ └────────────┘
```

## 🌱 Why I built it

I wanted to explore how a dedicated hardware platform can handle **timestamped data storage** using a microcontroller, RTC and external EEPROM. This project gave me practical experience in embedded hardware design and connecting memory, timing and communication blocks on a custom PCB.

## 🔗 Project repository

<p align="center">
  <a href="https://lnkd.in/gq3qwvUh"><b>➡️ Explore the project on GitHub</b></a>
</p>

Feedback, testing ideas and collaboration are always welcome! ⭐

---

<p align="center">
  Built by <b>Mahesh Thilak K</b><br />
  <sub>Embedded Systems • PCB Design • Hardware Development</sub>
</p>
