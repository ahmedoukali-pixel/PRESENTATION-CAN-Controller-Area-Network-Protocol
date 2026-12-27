# CAN Bus | Interactive Technical Encyclopedia

**A Practical Learning Resource for Embedded Systems, Electronics & Automotive Communication**

[![Presentation](https://img.shields.io/badge/Interactive%20Presentation-Live-00BFA6?style=for-the-badge&logo=github)](https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/)
[![Slides](https://img.shields.io/badge/Slides-60-2563EB?style=for-the-badge)](https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/)
[![Languages](https://img.shields.io/badge/Languages-Arabic%20%7C%20English-7C3AED?style=for-the-badge)](https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/)

---

## Project Overview

The **CAN (Controller Area Network) Interactive Technical Encyclopedia** is an educational engineering project designed to explain CAN communication through structured technical content, interactive presentation, and practical hardware documentation.

The project combines:

- A 60-slide interactive bilingual presentation.
- Embedded systems hardware documentation.
- Arduino UNO and CAN interface exploration.
- SPI communication and CAN architecture.
- Practical connection references and engineering explanations.

**Primary objective:** Bridge the gap between theoretical communication protocols and practical embedded systems engineering.

## Interactive Presentation

Explore the complete presentation:

**[OPEN THE LIVE PRESENTATION →](https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/)**

| Feature | Description |
|---|---|
| Content | 60 structured slides |
| Languages | Arabic and English |
| Navigation | Interactive slide navigation |
| Display | Fullscreen presentation |
| Input | Keyboard and touch interaction |
| Platform | Web browser |

---

## Hardware Platform

### 01 — Arduino UNO R3

![Arduino UNO R3](assets/images/arduino-uno-r3.jpg)

The Arduino UNO R3 is an open-source microcontroller development board based on the ATmega328P.

It provides the processing platform for experimenting with SPI communication and external CAN controller modules.

**Technical specifications**

| Parameter | Value |
|---|---|
| Microcontroller | ATmega328P |
| Operating voltage | 5 V |
| Clock frequency | 16 MHz |
| Digital I/O | 14 |
| PWM outputs | 6 |
| Analog inputs | 6 |
| Flash memory | 32 KB |
| SRAM | 2 KB |
| EEPROM | 1 KB |
| Communication | UART, SPI, I²C |

Reference: [Arduino UNO R3 Official Documentation](https://store.arduino.cc/products/arduino-uno-rev3)

### 02 — CAN Interface Hardware

![CAN Interface Module - Actual Hardware](assets/images/can-module-front.jpg)

**Hardware inspection**

The photographed module provides an SPI-style microcontroller interface and a two-terminal CAN bus connection.

Visible interface labels:

| Board marking | Interface function |
|---|---|
| VCC | Module power input |
| GND | Ground |
| CS | Chip Select |
| SO | Serial Data Output |
| SI | Serial Data Input |
| SCK | Serial Clock |
| INT | Interrupt output |
| CANH | CAN High |
| CANL | CAN Low |

The board resembles an SPI-based CAN controller module. However, the exact controller and transceiver part numbers require confirmation from their IC markings.

**Engineering note:** MCP2515 is discussed as a reference CAN controller architecture, not as a verified identification of the photographed IC.

---

## Communication Architecture

The following diagram illustrates the functional architecture of an SPI-based CAN interface.

```text
+---------------------------+
|       Arduino UNO         |
|       ATmega328P          |
+-------------+-------------+
              |
              | SPI
              |
       +------+------+
       |             |
       | CS / SCK    |
       | MOSI / MISO |
       |             |
+------+-------------+------+
|     CAN Controller        |
|  Example: MCP2515         |
+-------------+-------------+
              |
              | TXCAN / RXCAN
              |
+-------------+-------------+
|       CAN Transceiver     |
+-------------+-------------+
              |
         CANH / CANL
              |
       +------+------+
       |             |
       | CAN Bus     |
       |             |
   Node A          Node B
```

The CAN controller handles protocol-level operations, while the transceiver provides the physical differential bus interface.

Reference: [Microchip MCP2515 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP2515-Family-Data-Sheet-DS20001801K.pdf)

---

## Arduino UNO — SPI Connection Reference

Typical wiring for an Arduino UNO using the standard hardware SPI interface:

| CAN Module | Arduino UNO | Function |
|---|---|---|
| CS | D10 | Chip Select |
| SI | D11 (MOSI) | SPI Data Input |
| SO | D12 (MISO) | SPI Data Output |
| SCK | D13 (SCK) | SPI Clock |
| INT | D2 | Interrupt |
| GND | GND | Common Ground |
| VCC | Verify module rating | Power |

The CS and INT pins are configurable in software, depending on the module and implementation.

**Electrical precautions**

- Verify the module supply voltage before connecting VCC.
- Confirm logic-level compatibility between the module and Arduino.
- Connect CANH to CANH and CANL to CANL.
- Use a properly terminated CAN bus.
- A conventional high-speed CAN bus uses 120 Ω termination at each physical end of the bus, not at every node.

---

## CAN Protocol Fundamentals

The technical study covers the following concepts:

| Subject | Engineering focus |
|---|---|
| CAN Architecture | Distributed communication |
| CAN Frames | Data and control fields |
| Arbitration | Priority-based bus access |
| Identifiers | Standard and extended IDs |
| Bit Timing | Synchronization and sampling |
| CRC | Error detection |
| ACK | Frame acknowledgment |
| Error Handling | Error states and confinement |
| Bus Termination | Physical-layer integrity |
| SPI | MCU-to-controller communication |

### CAN Frame Structure

A classical CAN frame includes:

1. Start of Frame (SOF)
2. Arbitration Field
3. Control Field
4. Data Field
5. CRC Field
6. ACK Field
7. End of Frame (EOF)

Classical CAN supports up to 8 data bytes per frame.

---

## Engineering Applications

- Automotive electronic control units (ECUs).
- Industrial automation.
- Distributed embedded controllers.
- Robotics and motion control.
- Agricultural machinery.
- Sensor and actuator networks.

---

## Repository Structure

```text
PRESENTATION-CAN-Controller-Area-Network-Protocol/
│
├── index.html
├── README.md
│
└── assets/
    └── images/
        ├── arduino-uno-r3.jpg
        ├── can-module-front.jpg
        └── arduino-can-wiring.png
```

The image files should be uploaded to their corresponding paths before the README image references are expected to render.

---

## Technology Stack

| Technology | Role |
|---|---|
| HTML5 | Presentation structure |
| CSS3 | Interface and visual layout |
| JavaScript | Interactive presentation |
| Arduino C/C++ | Embedded development reference |
| SPI | Peripheral communication |
| CAN | Distributed communication protocol |
| GitHub Pages | Static website hosting |

---

## Technical References

1. [Arduino UNO R3 — Official Product Documentation](https://store.arduino.cc/products/arduino-uno-rev3)
2. [Microchip MCP2515 — Product Page](https://www.microchip.com/en-us/product/mcp2515)
3. [Microchip MCP2515 — Family Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP2515-Family-Data-Sheet-DS20001801K.pdf)

---

## Author

**Ahmed Oukali**

Embedded Systems & Electronics Engineering

[GitHub](https://github.com/ahmedoukali-pixel) · [LinkedIn](https://www.linkedin.com/in/oukali-ahmed/) · [Portfolio](https://ahmedoukali-pixel.github.io/Portfolio1/)

---

<p align="center">

**LEARN · ANALYZE · IMPLEMENT · INNOVATE**

*Exploring the engineering behind intelligent communication systems.*

</p>
