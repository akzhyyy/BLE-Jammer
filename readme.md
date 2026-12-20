
#  BLE Jammer

The ESP32-BlueJammer (Bluetooth jammer, BLE jammer, WiFi jammer, RC jammer) disrupts various devices using an ESP32 and nRF24 modules, causing plenty of noise and sending unnecessary packets (DoS).

It interrupts:
The whole 2.4GHz broadband! Everything that works on 2.4GHz is being interfered, like:
audio in speakers being transmitted over bluetooth, microphones on 2.4GHz, smartphone connections, WiFi, RC Drones (etc.), IoT devices, smart gadgets, wireless keyboard & mouse, just anything on 2.4GHz!

Ideal for controlled disruption and security testing. Based on 2.4GHz communication.

It has a big range (over 30Meters+ - may vary on your antenna and hardware setup!) on newest Bluetooth versions with casual 2.4GHz antennas, you can easily increase this as well by taking some simple "bigger" router antennas. An amplifier (2.4GHz) may be a good option too!

Remember that jamming is illegal and should not be used with malicious intent!

No simulations, just actual hardware, testing, and getting hands-on with wireless technology. 

##  Key Characteristics
Dual nRF24L01 radios (HSPI + VSPI)
ESP32-based architecture
Deterministic SPI pin mapping
Push-button controlled operation
Modular, hardware-focused firmware design
Suitable for BLE security research and RF experimentation

## 🧠 System Overview
The firmware initializes two independent SPI buses on the ESP32 to control two nRF24L01 modules simultaneously.
A physical push button is used to trigger operational logic, allowing deterministic testing workflows without serial interaction.

This architecture enables:

Parallel RF operations
Stable timing behavior
Reduced bus contention
Clean separation of hardware responsibilities

## 🔧 Hardware Requirements

Microcontroller	ESP32
RF Module	nRF24L01 × 2
Input	Push Button
Power	Stable 3.3V (external regulator recommended)



## Pin Configuration
# nRF24L01 – HSPI Bus
 Signal   	GPIO
 SCK	      14
 MISO     	12
 MOSI	      13
 CS	        15
 CE	        16
 
# nRF24L01 – VSPI Bus
Signal	GPIO
 SCK	    18
 MISO   	19
 MOSI   	23
 CS	      21
 CE	      22

# Control Input
Component	   GPIO
Push Button 	33



## 🧪 Intended Research Use

BLE resilience testing
RF interference analysis
Wireless protocol research
Embedded systems experimentation
Defensive security validation


## 🚫 Ethical & Legal Disclaimer

This firmware must not be used:

In public RF environments
Against third‑party devices
In violation of local laws or regulations
#The author# assumes no responsibility for misuse.

##  Project Status

**Completed & Operational** — Built, tested, and currently being used for controlled wireless security experiments.

##  Disclaimer

This project is intended for educational purposes and authorized laboratory research only. RF interference can disrupt legitimate wireless communications. Use only in legally authorized, controlled environments and follow applicable radio regulations.

---

**Real hardware. Real experiments. No simulation-only stuff.** 

---

## Author 

**Akzhyyy**
