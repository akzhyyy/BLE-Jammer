
# 🔵 BLE Jammer

A hardware-based wireless security research project built using an **ESP32 and two nRF24L01 RF transceiver modules**.

This project focuses on 2.4 GHz wireless communication, RF behavior, and interference research through real hardware experimentation. No simulation-only stuff — everything runs on actual hardware. ⚡

## ✨ Key Characteristics

- Dual **nRF24L01** radios (HSPI + VSPI)
- ESP32-based architecture
- Deterministic SPI pin mapping
- Push-button controlled operation
- Modular, hardware-focused firmware design
- Suitable for wireless security research and RF experimentation

---

## 🧠 System Overview

The firmware initializes **two independent SPI buses** on the ESP32 to control two nRF24L01 modules simultaneously.

A physical push button is used to trigger operational logic, allowing controlled and repeatable testing workflows without requiring serial interaction.

This architecture enables:

- Parallel RF operations
- Stable timing behavior
- Reduced bus contention
- Clean separation of hardware responsibilities

---

## 🔧 Hardware Requirements

| **Component** | **Description** |
|---|---|
| Microcontroller | ESP32 |
| RF Module | nRF24L01 × 2 |
| Input | Push Button |
| Power | Stable 3.3V (external regulator recommended) |

---

## 🔌 Pin Configuration

### nRF24L01 – HSPI Bus

| **Signal** | **GPIO** |
|---|---:|
| SCK | 14 |
| MISO | 12 |
| MOSI | 13 |
| CS | 15 |
| CE | 16 |

### nRF24L01 – VSPI Bus

| **Signal** | **GPIO** |
|---|---:|
| SCK | 18 |
| MISO | 19 |
| MOSI | 23 |
| CS | 21 |
| CE | 22 |

### Control Input

| **Component** | **GPIO** |
|---|---:|
| Push Button | 33 |

---

## ⚙️ Software Platform

- Arduino framework for ESP32
- SPI-based RF control
- Hardware-oriented firmware structure
- Dual SPI bus communication

---

## 🧪 Intended Research Use

- Wireless resilience testing
- RF interference analysis
- Wireless protocol research
- Embedded systems experimentation
- Defensive security validation

---

## ⚡ Project Status

**Completed & Operational** ✅

The hardware has been assembled, firmware implemented, and the system tested for hands-on wireless security experimentation.

---

## 🚫 Ethical & Legal Disclaimer

This project is intended strictly for educational purposes and authorized laboratory research.

This firmware must not be used:

- In public RF environments.
- Against third-party devices or networks.
- To disrupt legitimate wireless communications.
- In violation of applicable laws or radio regulations.

The author assumes no responsibility for unauthorized use or misuse of this project. Users are responsible for ensuring compliance with local laws and regulations.

---

**Built with ESP32, dual nRF24L01 modules, and a whole lot of curiosity about wireless security.** 🔥
