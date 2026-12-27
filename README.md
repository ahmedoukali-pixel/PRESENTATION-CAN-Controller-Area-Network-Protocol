# CAN Bus | Interactive Technical Encyclopedia

<p align="center">
  <strong>CONTROLLER AREA NETWORK</strong>
  <br/>
  An Interactive Engineering & Embedded Systems Learning Project
  <br/><br/>
  Arabic 🇩🇿 · English 🌍
</p>

<p align="center">
  <a href="https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/">
    <img src="https://img.shields.io/badge/EXPLORE-LIVE%20PRESENTATION-00A896?style=for-the-badge&logo=github" alt="Live Presentation"/>
  </a>
  <a href="https://github.com/ahmedoukali-pixel/PRESENTATION-CAN-Controller-Area-Network-Protocol">
    <img src="https://img.shields.io/badge/PROJECT-REPOSITORY-181717?style=for-the-badge&logo=github" alt="Repository"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Slides-60-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Languages-Arabic%20%7C%20English-purple?style=flat-square"/>
  <img src="https://img.shields.io/badge/Platform-GitHub%20Pages-success?style=flat-square"/>
  <img src="https://img.shields.io/badge/Domain-Embedded%20Systems-orange?style=flat-square"/>
</p>

---

## 01. Introduction

The **Controller Area Network (CAN Bus)** is a robust serial communication protocol widely used in automotive electronics, industrial automation, robotics, and distributed embedded systems.

This project provides an interactive technical learning environment dedicated to understanding CAN communication, from fundamental concepts to hardware-oriented implementation.

It combines a bilingual technical presentation with practical hardware documentation, connecting communication theory, microcontroller interfaces, and physical-layer concepts.

### Project Objectives

- Understand CAN Bus architecture and communication principles.
- Explore CAN frame structures and message identification.
- Study arbitration, synchronization, and error handling.
- Understand the relationship between CAN controllers and transceivers.
- Explore SPI communication between microcontrollers and external CAN controllers.
- Connect theoretical knowledge with practical embedded hardware.

---

## 02. Interactive Technical Presentation

<p align="center">
  <a href="https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/">
    <img src="https://img.shields.io/badge/OPEN%20INTERACTIVE%20PRESENTATION-Launch%20Now-2563EB?style=for-the-badge" alt="Launch Presentation"/>
  </a>
</p>

The project includes a 60-slide interactive presentation covering CAN Bus concepts in Arabic and English.

### Presentation Features

| Feature | Description |
|---|---|
| Technical Content | 60 structured slides |
| Languages | Arabic and English |
| Navigation | Interactive slide navigation |
| Display | Fullscreen presentation |
| Interaction | Keyboard and touch controls |
| Accessibility | Browser-based access |
| Hosting | GitHub Pages |

**[Launch the presentation →](https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/)**

---

## 03. Hardware Architecture

The practical hardware section explores the relationship between a microcontroller, an external CAN controller, and the physical CAN network.

### 3.1 Arduino UNO R3

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/1/12/Arduino_uno_r3.jpg" alt="Arduino UNO R3 Development Board" width="480"/>
</p>

The Arduino UNO R3 is a microcontroller development board based on the ATmega328P.

It can be used as an experimental platform for studying SPI communication and interfacing with external CAN controller modules.

**Technical Specifications**

| Parameter | Specification |
|---|---|
| Microcontroller | ATmega328P |
| Operating Voltage | 5V |
| Clock Speed | 16 MHz |
| Digital I/O Pins | 14 |
| PWM Outputs | 6 |
| Analog Inputs | 6 |
| Flash Memory | 32 KB |
| SRAM | 2 KB |
| EEPROM | 1 KB |
| Communication | UART, SPI, I²C |

Reference: [Arduino UNO R3 Official Documentation](https://docs.arduino.cc/hardware/uno-rev3/)

### 3.2 CAN Interface Module

<p align="center">
  <img src="https://robocraze.com/cdn/shop/products/mcp_1000x.jpg?v=1743774979" alt="MCP2515 CAN Interface Module" width="420"/>
</p>

The project explores an SPI-based CAN interface module similar to the MCP2515-based hardware architecture.

A typical implementation consists of two main functional components:

**CAN Controller**

The MCP2515 is an independent CAN controller that communicates with the microcontroller through SPI.

Its responsibilities include:
- CAN frame transmission and reception.
- Message filtering and acceptance masks.
- Message buffering.
- Arbitration and error management.

**CAN Transceiver**

The transceiver provides the electrical interface between the controller's logic signals and the differential CAN bus.

It handles:
- CANH and CANL signaling.
- Differential transmission and reception.
- Physical-layer electrical interfacing.

*Hardware identification note: The exact IC models on the photographed module must be confirmed from their component markings. MCP2515 is used here as a reference architecture, not as a confirmed identification of every component.*

---

## 04. System Communication Architecture

The following architecture illustrates a typical microcontroller-to-CAN-network implementation.

```text
             MICROCONTROLLER
             +-------------+
             | Arduino UNO |
             |  ATmega328P |
             +------+------+
                    |
                    | SPI
                    |
             +------+------+
             | CAN         |
             | Controller  |
             | MCP2515     |
             +------+------+
                    |
                    | TXCAN / RXCAN
                    |
             +------+------+
             | CAN         |
             | Transceiver |
             +------+------+
                    |
              CANH / CANL
                    |
          +---------+---------+
          |                   |
      +---+---+           +---+---+
      | Node A|           | Node B|
      +-------+           +-------+
```

### Communication Sequence

1. The microcontroller prepares a CAN message.
2. The message is transferred through the SPI interface.
3. The CAN controller processes the message.
4. The transceiver converts the logic-level signals into differential bus signaling.
5. The message is transmitted over CANH and CANL.
6. Other connected nodes receive and process the message.

---

## 05. Arduino UNO – CAN Module Connections

The following table describes a typical SPI connection using the Arduino UNO hardware SPI pins.

| CAN Module | Arduino UNO | Function |
|---|---|---|
| VCC | 5V* | Power |
| GND | GND | Ground |
| CS | D10 | Chip Select |
| SI | D11 | MOSI |
| SO | D12 | MISO |
| SCK | D13 | SPI Clock |
| INT | D2 | Interrupt |
| CANH | CANH | Differential Bus |
| CANL | CANL | Differential Bus |

<p align="center">
  <img src="https://cdn.shopify.com/s/files/1/0559/1970/6265/files/Untitled_design_-_2026-12-10T155927.764.png?v=1796898586" alt="Arduino UNO and CAN Module Wiring Reference" width="700"/>
</p>

**Electrical considerations**

- Verify the module's supply-voltage requirements.
- Verify logic-level compatibility before connecting SPI signals.
- Connect CANH to CANH and CANL to CANL.
- Use appropriate bus termination.
- A conventional high-speed CAN network uses 120 Ω termination at each physical end of the bus.
- Do not connect CANH or CANL directly to ordinary Arduino GPIO pins.

*The wiring shown is a reference configuration and must be checked against the exact module revision.*

---

## 06. CAN Protocol Fundamentals

The technical documentation focuses on the following areas:

| Concept | Description |
|---|---|
| CAN Architecture | Distributed communication architecture |
| Standard Identifier | 11-bit CAN identifier |
| Extended Identifier | 29-bit CAN identifier |
| Arbitration | Priority-based bus access |
| Data Frame | Message transmission structure |
| Remote Frame | Classical CAN remote request |
| Error Frame | Error signaling |
| CRC | Cyclic redundancy check |
| ACK | Acknowledgment mechanism |
| Bit Timing | Synchronization and sampling |
| Termination | Physical bus impedance |
| Error Confinement | Error-active, error-passive and bus-off states |

### Classical CAN Frame Structure

A classical CAN data frame consists of:

1. Start of Frame (SOF)
2. Arbitration Field
3. Control Field
4. Data Field
5. CRC Field
6. Acknowledgment Field (ACK)
7. End of Frame (EOF)

Classical CAN supports up to 8 data bytes per frame.

---

## 07. Engineering Applications

CAN communication is used in several engineering domains:

- Automotive Electronic Control Units (ECUs).
- Industrial automation and control.
- Robotics and autonomous systems.
- Distributed sensor networks.
- Agricultural machinery.
- Embedded monitoring systems.
- Vehicle diagnostics and control.

---

## 08. Technology Stack

| Technology | Application |
|---|---|
| HTML5 | Presentation structure |
| CSS3 | User interface and visual design |
| JavaScript | Interactive functionality |
| Arduino C/C++ | Embedded programming reference |
| SPI | Microcontroller-to-controller communication |
| CAN | Distributed communication protocol |
| GitHub Pages | Static web hosting |
| Git | Version control |

---

## 09. Repository Structure

```text
PRESENTATION-CAN-Controller-Area-Network-Protocol/
│
├── index.html
├── README.md
│
└── .gitignore
```

The current repository contains the interactive presentation and its documentation. Additional hardware examples and software simulations can be introduced as separate future modules.

---

## 10. Technical References

The following resources provide authoritative technical information:

1. [Arduino UNO R3 — Official Documentation](https://docs.arduino.cc/hardware/uno-rev3/)
2. [Microchip MCP2515 — Product Page](https://www.microchip.com/en-us/product/mcp2515)
3. [Microchip MCP2515 — Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP2515-Family-Data-Sheet-DS20001801K.pdf)
4. [CAN in Automation — Technical Organization](https://www.can-cia.org/)

---

## 11. Author

<p align="center">
  <strong>AHMED OUKALI</strong>
  <br/>
  Embedded Systems & Electronics Engineering
  <br/><br/>
  <a href="https://github.com/ahmedoukali-pixel">GitHub</a>
  ·
  <a href="https://www.linkedin.com/in/oukali-ahmed/">LinkedIn</a>
  ·
  <a href="https://ahmedoukali-pixel.github.io/Portfolio1/">Portfolio</a>
</p>

---

<p align="center">
  <strong>UNDERSTAND THE PROTOCOL. MASTER THE HARDWARE. BUILD THE SYSTEM.</strong>
  <br/><br/>
  <em>Exploring intelligent communication through Embedded Systems and Electronics.</em>
</p>
